# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/PlatformAppleSimulator.h

## Purpose
This header declares `PlatformAppleSimulator`, the common Darwin-derived platform class used by multiple Apple simulator plugins.

## Important APIs/data structures
The class derives from `PlatformDarwin` and declares lifecycle functions, a parameterized constructor, static `CreateInstance`, `LaunchProcess`, `GetStatus`, `ConnectRemote`, `DisconnectRemote`, `DebugProcess`, `GetSupportedArchitectures`, `GetSharedModule`, `FindProcesses`, and `AddClangModuleCompilationOptions`. Protected state records class/plugin metadata, CoreSimulator path/device, simulator product family, OS type, supported triples, primary/secondary SDK names, SDK cache state, and `XcodeSDK::Type`. Private `GetSymbolFile` resolves platform files to local symbol files.

## Control flow
Simulator-specific platform variants call the static `CreateInstance` with variant metadata. Runtime calls use selected CoreSimulator devices and cached SDK information to launch, attach, locate modules, and report status. `AddClangModuleCompilationOptions` delegates back to Darwin with the simulator SDK type.

## Dependencies
The header depends on `PlatformDarwin.h`, CoreSimulator support headers, LLDB utility classes (`ConstString`, `FileSpec`, `ProcessInfo`, `Status`, `XcodeSDK`), LLVM triple/string containers, STL mutex/optional/vector, and LLDB forward declarations.

## Integration points
It bridges generic Darwin platform behavior and Apple simulator-specific CoreSimulator APIs. The plugin variants in the implementation use this class to register iOS, tvOS, watchOS, and XR simulator platforms.

## Risks
The class stores selected simulator device state in-process, so command ordering affects launch behavior. SDK lookup state is cached. The CoreSimulator dependency is Apple-specific and guarded in implementation, but the header still exposes CoreSimulator types, tying consumers to the objcxx support layer.

## Test/build signals
Header build coverage is Darwin-sensitive because CoreSimulator support must be available when simulator sources are compiled. Tests should validate variant construction metadata, architecture list conversion from triples, and SDK-type option delegation.
