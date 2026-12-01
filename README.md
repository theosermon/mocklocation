# mocklocation
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
plugins {
    id("com.android.application") version "8.7.3" apply false
    id("org.jetbrains.kotlin.android") version "2.0.21" apply false
}

android.useAndroidX=true
kotlin.code.style=official
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.example.mocklocator"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.example.mocklocator"
        minSdk = 26
        targetSdk = 35
        versionCode = 1
        versionName = "1.0"
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions {
        jvmTarget = "17"
    }
}

dependencies {
    implementation("androidx.appcompat:appcompat:1.7.0")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.9.0")
}
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.example.mocklocator"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.example.mocklocator"
        minSdk = 26
        targetSdk = 35
        versionCode = 1
        versionName = "1.0"
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions {
        jvmTarget = "17"
    }
}

dependencies {
    implementation("androidx.appcompat:appcompat:1.7.0")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.9.0")
}
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission
        android:name="android.permission.ACCESS_MOCK_LOCATION"
        tools:ignore="MockLocation" />

    <application
        android:label="Mock Locator"
        android:theme="@style/Theme.AppCompat.DayNight.DarkActionBar">
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
package com.example.mocklocator

import android.Manifest
import android.content.Context
import android.location.Location
import android.location.LocationManager
import android.location.provider.ProviderProperties
import android.os.Build
import android.os.Bundle
import android.os.SystemClock
import android.text.InputType
import android.widget.Button
import android.widget.EditText
import android.widget.LinearLayout
import android.widget.Toast
import androidx.activity.result.contract.ActivityResultContracts
import androidx.appcompat.app.AppCompatActivity
import kotlinx.coroutines.*

class MainActivity : AppCompatActivity() {

    private lateinit var locationManager: LocationManager
    private var mockJob: Job? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        locationManager = getSystemService(Context.LOCATION_SERVICE) as LocationManager

        val permissionLauncher = registerForActivityResult(
            ActivityResultContracts.RequestPermission()
        ) {}
        permissionLauncher.launch(Manifest.permission.ACCESS_FINE_LOCATION)

        val latInput = EditText(this).apply {
            hint = "Latitude (e.g. 39.9042)"
            inputType = InputType.TYPE_CLASS_NUMBER or
                InputType.TYPE_NUMBER_FLAG_DECIMAL or
                InputType.TYPE_NUMBER_FLAG_SIGNED
        }
        val lonInput = EditText(this).apply {
            hint = "Longitude (e.g. 116.4074)"
            inputType = InputType.TYPE_CLASS_NUMBER or
                InputType.TYPE_NUMBER_FLAG_DECIMAL or
                InputType.TYPE_NUMBER_FLAG_SIGNED
        }
        val btnStart = Button(this).apply { text = "Start Mock Location" }
        val btnStop = Button(this).apply { text = "Stop" }

        val layout = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(48, 64, 48, 48)
            addView(latInput)
            addView(lonInput)
            addView(btnStart)
            addView(btnStop)
        }
        setContentView(layout)

        btnStart.setOnClickListener {
            val lat = latInput.text.toString().toDoubleOrNull()
            val lon = lonInput.text.toString().toDoubleOrNull()
            if (lat == null || lon == null) {
                Toast.makeText(this, "Enter valid coordinates", Toast.LENGTH_SHORT).show()
                return@setOnClickListener
            }
            try {
                startMocking(lat, lon)
                Toast.makeText(this, "Mock location active", Toast.LENGTH_SHORT).show()
            } catch (_: SecurityException) {
                Toast.makeText(
                    this,
                    "Select Mock Locator in Developer Options first",
                    Toast.LENGTH_LONG
                ).show()
            }
        }

        btnStop.setOnClickListener {
            stopMocking()
            Toast.makeText(this, "Mock location stopped", Toast.LENGTH_SHORT).show()
        }
    }

    private fun startMocking(latitude: Double, longitude: Double) {
        stopMocking()
        try {
            locationManager.removeTestProvider(LocationManager.GPS_PROVIDER)
        } catch (_: Exception) {}

        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            locationManager.addTestProvider(
                LocationManager.GPS_PROVIDER,
                false, false, false, false,
                true, true, true,
                ProviderProperties.POWER_USAGE_LOW,
                ProviderProperties.ACCURACY_FINE
            )
        } else {
            @Suppress("DEPRECATION")
            locationManager.addTestProvider(
                LocationManager.GPS_PROVIDER,
                false, false, false, false,
                true, true, true,
                1, 1
            )
        }
        locationManager.setTestProviderEnabled(LocationManager.GPS_PROVIDER, true)

        mockJob = CoroutineScope(Dispatchers.Default).launch {
            while (isActive) {
                val loc = Location(LocationManager.GPS_PROVIDER).apply {
                    this.latitude = latitude
                    this.longitude = longitude
                    altitude = 10.0
                    time = System.currentTimeMillis()
                    elapsedRealtimeNanos = SystemClock.elapsedRealtimeNanos()
                    accuracy = 3.0f
                }
                locationManager.setTestProviderLocation(LocationManager.GPS_PROVIDER, loc)
                delay(1000L)
            }
        }
    }

    private fun stopMocking() {
        mockJob?.cancel()
        mockJob = null
        try {
            locationManager.setTestProviderEnabled(LocationManager.GPS_PROVIDER, false)
            locationManager.removeTestProvider(LocationManager.GPS_PROVIDER)
        } catch (_: Exception) {}
    }

    override fun onDestroy() {
        super.onDestroy()
        stopMocking()
    }
}


