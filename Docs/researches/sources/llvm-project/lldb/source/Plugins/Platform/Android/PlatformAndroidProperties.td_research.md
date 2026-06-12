# Research: sources/llvm-project/lldb/source/Plugins/Platform/Android/PlatformAndroidProperties.td

## Purpose
This TableGen file defines the Android platform plugin's LLDB settings.

## Important APIs/data structures
It includes `PropertiesBase.td` and defines one property under `Definition = "android"` and `Path = "platform.plugin.remote-android"`: `PlatformPackageName`, exposed as `package-name` with type `String`, global scope, default empty string, and a description explaining `run-as` use for package-user shell commands.

## Control flow
During the build, `lldb_tablegen` consumes this file to generate property definitions, enum definitions, and JSON metadata. At runtime, `PlatformAndroid::DebuggerInitialize` installs these generated properties into the debugger setting tree, and `PlatformAndroid::GetPropertyPackageName` reads the generated enum index.

## Dependencies
The file depends on `include/lldb/Core/PropertiesBase.td` for the `Property`, `String`, `Global`, `DefaultStringValue`, and `Desc` definitions used by LLDB settings generation.

## Integration points
The generated files are included in `PlatformAndroid.cpp`. The setting controls `PlatformAndroid::GetRunAs`, which prefixes fallback shell commands with `run-as '<package>'` when the package name is non-empty.

## Risks
The property value is later embedded in shell command text. The implementation quotes it, but invalid package names or embedded quotes can still create command failures. Renaming the property or changing its generated enum order would require synchronized changes in `PlatformAndroid.cpp`.

## Test/build signals
Build signals are successful generation of `PlatformAndroidProperties.inc`, `PlatformAndroidPropertiesEnum.inc`, and `PlatformAndroidProperties.json`. Runtime tests should verify the setting exists at `platform.plugin.remote-android.package-name`, defaults to empty, and changes the generated `run-as` prefix.
