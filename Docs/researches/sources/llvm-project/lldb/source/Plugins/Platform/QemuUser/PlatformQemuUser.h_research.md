# Research: sources/llvm-project/lldb/source/Plugins/Platform/QemuUser/PlatformQemuUser.h

## Purpose
Declares the QEMU user-mode platform plugin.

## Important APIs/data structures
`PlatformQemuUser` derives from `Platform` and exposes lifecycle methods, plugin metadata, user ID resolver, architecture support, `DebugProcess`, unsupported attach/process enumeration methods, always-connected status, target environment, and host-delegated mmap argument conversion.

## Control flow
The class behaves as a host-like platform that launches QEMU locally, but it still uses a GDB remote process connection internally during debug launch.

## Dependencies
Includes `Host`, `HostInfo`, and `Platform`; uses LLDB process, debugger, target, environment, and mmap types.

## Integration points
Registered under `qemu-user` and controlled by settings generated from `PlatformQemuUserProperties.td`.

## Risks
The constructor marks the platform as host while attach/enumeration are unsupported, so callers must use capability methods and error returns rather than assuming full host behavior.

## Test/build signals
Compile checks should cover private factory/debugger initialization. Runtime checks should validate `IsConnected`, unsupported operations, architecture support, launch, and environment reporting.
