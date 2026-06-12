# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_platform.h

## Purpose
This header centralizes TSan's platform address-space layouts and mapping helpers. It defines how application memory, shadow memory, metadata shadow, heap regions, and special regions are selected for supported 64-bit platforms and for Go vs C/C++ runtimes.

## Important APIs/Data Structures
The key data structures are the `Mapping*` structs, each exposing constants such as `kLoAppMemBeg`, `kShadowBeg`, `kMetaShadowBeg`, `kHeapMemBeg`, `kShadowMsk`, `kShadowXor`, and `kShadowAdd`. `SelectMapping` dispatches to the right mapping based on compile-time platform and runtime `vmaSize`. Helper APIs include `LoAppMemBeg`, `ShadowBeg`, `MetaShadowEnd`, `IsAppMem`, `IsShadowMem`, `MemToShadow`, `MemToMeta`, `ShadowToMem`, `CompressAddr`, and `RestoreAddr`.

## Control Flow
Consumers call small inline accessors. Those accessors instantiate a function object such as `MappingField`, `IsAppMemImpl`, `MemToShadowImpl`, or `RestoreAddrImpl` via `SelectMapping`. The mapping selection either returns a single compile-time mapping or switches on `vmaSize` for architectures with multiple virtual memory sizes. Address translation strips memory tags, applies mapping masks/xors/addends, and asserts application-memory membership in debug checks.

## Dependencies
The header includes `sanitizer_common/sanitizer_common.h` and `tsan_defs.h`. It exports declarations implemented by platform files, including `InitializePlatform`, `InitializePlatformEarly`, `CheckAndProtect`, `InitializeShadowMemoryPlatform`, `WriteMemoryProfile`, file-descriptor extraction helpers, `ExtractLongJmpSp`, TLS imitation, and thread-state cleanup hooks.

## Integration Points
All runtime files that need shadow/meta conversion include this header. POSIX memory initialization uses its region boundaries, access instrumentation uses `MemToShadow`, report restoration uses `RestoreAddr`, allocator configuration uses heap ranges, and platform initialization validates `vmaSize` against these mappings.

## Risks
Incorrect constants can alias app, shadow, or meta regions and cause silent false positives, false negatives, or crashes. Some mappings explicitly mark broken properties, which warns that reverse mapping or linearity assumptions are not universally safe. Adding a platform requires synchronized changes in mapping structs, selection logic, allocator ranges, and platform initialization.

## Test/Build Signals
Useful signals include platform-specific builds for every selected mapping, debug assertions in `IsAppMem`/`MemToShadow`, process startup checks from `CheckAndProtect`, and tests that reports restore useful application addresses from compressed or shadow addresses.
