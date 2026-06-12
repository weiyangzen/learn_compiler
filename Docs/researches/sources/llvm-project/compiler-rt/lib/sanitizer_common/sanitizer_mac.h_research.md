# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_mac.h

## Purpose
`sanitizer_mac.h` declares Apple-specific sanitizer_common types and platform functions. It provides shared data structures for Mach-O memory mapping, version comparisons, reserved memory ranges, environment access, virtual-address restriction, and pthread introspection callbacks.

## Important APIs/Data Structures
- `MemoryMappingLayoutData` tracks current Mach-O image index, magic, file type, architecture, UUID, load command count/address, and instrumentation state.
- `VersionBase<VersionType>` implements `major.minor` comparison for typed version wrappers.
- `MacosVersion` and `DarwinKernelVersion` are strongly typed version records.
- `ReservedRange` records `[beg, end)` address intervals.
- `GetMacosAlignedVersion`, `GetDarwinKernelVersion`, `GetAppReservedRanges`, `GetEnviron`, and `RestrictMemoryToMaxAddress` declare Apple platform services.
- `ThreadEventCallbacks` stores create/start/terminate/destroy callbacks used by the pthread introspection hook.

## Control Flow
The header is active only under `SANITIZER_APPLE`. It defines lightweight records and callback aliases, then exposes functions implemented mainly in `sanitizer_mac.cpp` and `sanitizer_mac_libcdep.cpp`. Version comparison is encoded in `VersionBase` so OS-specific version types cannot be accidentally mixed without going through their wrapper type.

## Dependencies
The header depends on `sanitizer_common.h`, `sanitizer_platform.h`, and `sanitizer_posix.h`. It uses sanitizer types such as `u16`, `u32`, `u8`, `uptr`, `ModuleArch`, `InternalMmapVector`, and `kModuleUUIDSize`.

## Integration Points
Apple memory mapping code uses `MemoryMappingLayoutData`. Shadow-memory code consumes `ReservedRange`, `GetAppReservedRanges`, and `RestrictMemoryToMaxAddress`. Initialization and feature gating compare `MacosVersion` and `DarwinKernelVersion`. ThreadSanitizer-style thread tracking can install `ThreadEventCallbacks` to observe pthread and GCD worker lifecycle events.

## Risks
The data structure mirrors Mach-O loader state and must remain consistent with the implementation that walks load commands. Version alignment maps iOS/tvOS/watchOS into macOS-equivalent versions in the implementation, so users must understand that `MacosVersion` is normalized rather than always literal. The pthread introspection hook is process-global and callback lifetime must outlive the installed hook.

## Test/Build Signals
Build coverage should compile this header across Apple OS families and architectures. Tests should validate version comparison semantics, reserved range reporting, memory mapping iteration consumers, and pthread lifecycle callbacks installed through `InstallPthreadIntrospectionHook`.
