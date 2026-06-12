# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_mac.h

## Purpose
This header defines the Darwin-specific public contract shared by multiple sanitizer runtimes. It packages memory-mapping metadata, Darwin/macOS version abstractions, environment helpers, address-space restriction entry points, and pthread introspection callback types.

## Important APIs/data structures
- `MemoryMappingLayoutData`: state used while iterating Mach-O images and collecting module metadata, including architecture, UUID, load-command state, and whether an image is instrumented.
- `template <typename VersionType> struct VersionBase`: common comparison-enabled base for version pairs.
- `struct MacosVersion` and `struct DarwinKernelVersion`: typed wrappers around `(major, minor)` version pairs.
- Function declarations:
  - `GetMacosAlignedVersion`
  - `GetDarwinKernelVersion`
  - `GetEnviron`
  - `RestrictMemoryToMaxAddress`
  - `InstallPthreadIntrospectionHook`
- Thread lifecycle callback types:
  - `ThreadEventCallback`
  - `ThreadCreateEventCallback`
  - `ThreadEventCallbacks`

## Control flow
- The header itself is declarative. It establishes that:
  - OS versions are normalized through comparable typed structs,
  - runtimes can ask the mac backend to clamp the accessible VM range,
  - thread-lifecycle observers can register a callback bundle to receive create/start/terminate/destroy events.
- Compatibility macros around `TARGET_OS_OSX`, `TARGET_OS_IOS`, `TARGET_OS_TV`, and `TARGET_OS_WATCH` smooth differences across older Apple SDKs before the rest of the header is compiled.

## Dependencies
- `sanitizer_common.h`, `sanitizer_platform.h`, and `sanitizer_posix.h`.
- Apple SDK `TARGET_OS_*` feature macros.
- Generic module metadata constants like `kModuleUUIDSize` and `ModuleArch`.

## Integration points
- Implemented primarily by `sanitizer_mac.cpp` and `sanitizer_mac_libcdep.cpp`.
- Included by mac-specific allocator and runtime code that needs version checks, env access, or thread-introspection registration.
- `RestrictMemoryToMaxAddress` is consumed by Darwin dynamic shadow placement logic when the full address space is too fragmented.

## Risks
- Old-SDK compatibility macros are necessary but can hide unsupported combinations if downstream code assumes broader Apple-platform support.
- Version normalization encodes sanitizer policy, not raw OS numbering, so callers must understand the "aligned to macOS" convention.

## Test/build signals
- The header is gated by `SANITIZER_APPLE`; non-Apple targets do not see it.
- Type safety around version comparisons is a compile-time benefit.
- Runtime behavior is validated by the implementation files that consume the declared contracts.
