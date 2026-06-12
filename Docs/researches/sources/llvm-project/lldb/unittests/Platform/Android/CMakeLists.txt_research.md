# Research: sources/llvm-project/lldb/unittests/Platform/Android/CMakeLists.txt

## Purpose
This CMake file defines the Android platform unit-test target for LLDB.

## Important APIs and Data Structures
It uses `include_directories` to add the Android platform plugin source directory and `add_lldb_unittest` to create `AdbClientTests` from `AdbClientTest.cpp` and `PlatformAndroidTest.cpp`.

## Control Flow
During configuration, CMake adds the Android plugin include path, then registers the unit-test executable and links it with `lldbHostHelpers` and `lldbPluginPlatformAndroid`.

## Dependencies
The target depends on the Android platform plugin implementation and LLDB host helper library. The source files further rely on GoogleTest and GoogleMock.

## Integration Points
This file connects Android-specific platform and ADB tests into the LLDB unit-test build.

## Risks
The broad include directory reaches into plugin sources, so include path changes in the Android plugin tree can break these tests.

## Test/Build Signals
Successful CMake generation should produce an `AdbClientTests` target. Successful build confirms the Android plugin library and headers remain compatible with the tests.
