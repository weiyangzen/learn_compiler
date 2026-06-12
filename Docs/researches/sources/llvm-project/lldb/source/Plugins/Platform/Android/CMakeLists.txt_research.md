# Research: sources/llvm-project/lldb/source/Plugins/Platform/Android/CMakeLists.txt

## Purpose
This CMake file builds LLDB's Android platform plugin and generates the plugin's property definitions.

## Important APIs/data structures
It uses `lldb_tablegen` to generate `PlatformAndroidProperties.inc`, `PlatformAndroidPropertiesEnum.inc`, and `PlatformAndroidProperties.json` from `PlatformAndroidProperties.td`. It creates `lldbPluginPlatformAndroid` as a plugin library from `AdbClient.cpp`, `PlatformAndroid.cpp`, and `PlatformAndroidRemoteGDBServer.cpp`.

## Control flow
CMake first defines tablegen targets for property code and JSON output, then creates the plugin target. The plugin links LLVM `Support` and LLDB libraries `lldbCore`, `lldbHost`, `lldbValueObject`, `lldbPluginPlatformLinux`, and `lldbPluginPlatformGDB`. Explicit `add_dependencies` ensures the property include files and enum definitions exist before the plugin compiles.

## Dependencies
The target depends on the Linux platform plugin because Android derives from `PlatformLinux`, and on the GDB platform plugin because Android remote connections are implemented through a remote gdb-server platform wrapper. `lldbValueObject` is required by Android process/siginfo or property-related code in this plugin area.

## Integration points
This build file is included by the platform parent CMake file through `add_subdirectory(Android)`. The generated properties are included by `PlatformAndroid.cpp`, and the resulting plugin registers `remote-android`.

## Risks
If tablegen dependencies are missing, generated includes can race compilation. If `lldbPluginPlatformLinux` or `lldbPluginPlatformGDB` is not linked, Android inheritance and remote gdb-server forwarding will fail at link time. The JSON generation target is present for property metadata and can become stale if omitted from build rules.

## Test/build signals
Successful configuration should produce all three property artifacts. Successful compilation of `lldbPluginPlatformAndroid` validates the ADB, Android platform, and remote gdb-server sources together. Runtime smoke tests should verify the `remote-android` plugin registers and exposes the generated `package-name` property.
