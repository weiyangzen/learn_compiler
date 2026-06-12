# Research: sources/llvm-project/compiler-rt/lib/memprof/memprof_internal.h

## Purpose
Declares MemProf-private runtime utilities and global state shared across allocator, interceptors, platform setup, shadow setup, and initialization.

## Important APIs/Data Structures
Important declarations include `MemprofInitFromRtl`, `PrintAddressSpaceLayout`, `InitializeShadowMemory`, `ReplaceSystemMalloc`, `FindDynamicShadowStart`, thread-specific data functions `TSDInit`, `TSDGet`, `TSDSet`, `PlatformTSDDtor`, `MemprofDlSymNext`, globals `memprof_inited`, `memprof_timestamp_inited`, `memprof_init_is_running`, `death_callback`, and `memprof_init_timestamp_s`, plus configuration macros `MEMPROF_HAS_EXCEPTIONS` and `MEMPROF_DYNAMIC`.

## Control Flow
The header defines shared initialization flow: interceptors and allocator code can call `MemprofInitFromRtl`; platform code supplies shadow location and TSD behavior; runtime code uses globals to prevent recursive initialization and unsafe early timestamp use.

## Dependencies
Depends on MemProf flags and internal interface headers plus sanitizer common, libc, and stacktrace utilities.

## Integration Points
Integrates most MemProf translation units by centralizing cross-file prototypes and startup globals. It is the main private coordination header.

## Risks
Risks include global-state ordering bugs, recursive initialization, and inconsistent dynamic/static build assumptions from `MEMPROF_DYNAMIC`. TSD functions must match platform thread lifecycle expectations.

## Test/Build Signals
Build signals are conditional `PIC` selection for dynamic mode and successful resolution of platform-specific implementations. Tests should initialize via allocator, interceptors, and dynamic preload-style paths.

