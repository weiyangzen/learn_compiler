# Research: sources/gcc/libsanitizer/tsan/tsan_platform.h

## Purpose
This header defines ThreadSanitizer's platform address-space contract. It encodes the supported virtual memory layouts for each 64-bit target, exposes the address translation helpers used by the runtime, and declares the platform hooks implemented by the OS-specific `.cpp` files.

## Important APIs/data structures
- Mapping structs such as `Mapping48AddressSpace`, `MappingAarch64_39`, `MappingLoongArch64_47`, `MappingPPC64_*`, `MappingRiscv64_*`, `MappingS390x`, and the Go-specific mapping variants define constant region boundaries for application memory, shadow, meta shadow, heap, and VDSO space.
- The broken-mapping flags `kBrokenMapping`, `kBrokenReverseMapping`, `kBrokenLinearity`, and `kBrokenAliasedMetas` describe mapping invariants that are known not to hold on some layouts.
- `SelectMapping`, `ForEachMapping`, `MappingType`, and `MappingField` abstract over the active mapping selected from runtime `vmaSize` and compile-time target macros.
- Address conversion helpers such as `IsAppMem`, `IsShadowMem`, `IsMetaMem`, `MemToShadow`, `MemToMeta`, `ShadowToMem`, `CompressAddr`, and `RestoreAddrImpl` are the core API consumed by access tracking and memory management.
- Platform entry points declared here include `InitializePlatform`, `InitializePlatformEarly`, `CheckAndProtect`, `InitializeShadowMemoryPlatform`, `WriteMemoryProfile`, `ExtractResolvFDs`, `ExtractRecvmsgFDs`, `ExtractLongJmpSp`, `ImitateTlsWrite`, `call_pthread_cancel_with_cleanup`, `DestroyThreadState`, and `PlatformCleanUpThreadState`.

## Control flow
Initialization starts with `InitializePlatformEarly`, which sets `vmaSize`; every accessor then routes through `SelectMapping` to return constants from the active mapping. During runtime, address checks and conversions are inlined from this header on hot paths, so every memory access, shadow reset, and report address restoration depends on this selection logic staying consistent. The `.cpp` platform files implement the declared hooks once the mapping has been selected.

## Dependencies
This header depends on `sanitizer_common/sanitizer_common.h` and `tsan_defs.h` for basic integer types, assertions, and sanitizer-wide configuration. It intentionally avoids system headers and pushes OS-specific work into companion implementation files.

## Integration points
`tsan_rtl.h` and `tsan_rtl_access.cpp` use `MemToShadow`, `MemToMeta`, `IsAppMem`, and region bounds on nearly every access. `tsan_platform_posix.cpp` consumes the region accessors when reserving and protecting virtual address space. `tsan_report.cpp` and restore logic use `ShadowToMem` and address restoration to turn shadow state back into user-facing locations.

## Risks
The main risk is silent divergence between the encoded mapping and the actual kernel/userspace layout. The broken-mapping flags document layouts that violate reverse mapping or linearity assumptions; if code ignores those conditions, reports can point at wrong addresses or shadow/meta regions can alias. Because these helpers are inline and central, a bad constant corrupts behavior globally rather than failing locally.

## Test/build signals
The file enforces 64-bit-only support with `#error "Only 64-bit is supported"`. Extensive per-architecture comments document expected VM layouts and supported VMA widths, which are later validated by platform initialization code. The number of mapping variants and platform guards is a clear build signal that successful compilation depends on the toolchain exposing one of the known target combinations.
