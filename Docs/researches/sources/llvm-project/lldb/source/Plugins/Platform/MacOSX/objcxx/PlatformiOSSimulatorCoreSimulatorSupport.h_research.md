# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/objcxx/PlatformiOSSimulatorCoreSimulatorSupport.h

## Purpose
Declares C++ wrappers around Apple's CoreSimulator objects so LLDB simulator platforms can enumerate, rank, boot, shut down, and spawn simulator devices.

## Important APIs/data structures
The `CoreSimulatorSupport` namespace declares `Process`, `ModelIdentifier`, `DeviceType`, `OSVersion`, `DeviceRuntime`, `Device`, comparison operators, and `DeviceSet`. `DeviceType::ProductFamilyID` identifies iPhone, iPad, Apple TV, Apple Watch, and Apple XR families.

## Control flow
The wrappers hide Objective-C `id` values behind C++ methods and lazily cache model identifiers and runtime versions. `DeviceSet` offers all/available device discovery, filtering, iteration, family filtering, and choosing the "fanciest" device.

## Dependencies
Uses LLDB `ProcessLaunchInfo`, `Args`, `ConstString`, `Status`, `lldb::pid_t`, and Objective-C `id` on Apple or `void *` elsewhere for declarations.

## Integration points
Used by simulator platform code to discover CoreSimulator devices and launch processes through `Device::Spawn`.

## Risks
The header exposes opaque Objective-C state without ownership annotations. Version/model comparisons assume both sides have enough components for indexed access.

## Test/build signals
Compile checks should cover Apple and non-Apple declaration paths. Runtime validation should enumerate devices, filter available runtimes, compare versions/models, and launch a simulator process.
