# Research: sources/gcc/libsanitizer/asan/asan_internal.h

## Purpose
Defines core internal declarations, configuration toggles, and shared constants for the ASan runtime. It is the umbrella private header that most runtime source files depend on for initialization, platform hooks, thread/TSD support, shadow setup, and poisoning magic values.

## Important APIs/data structures
- Initialization and setup: `AsanInitFromRtl`, `TryAsanInitFromRtl`, `ApplyFlags`, `InitializeShadowMemory`, `ReplaceSystemMalloc`.
- Platform/runtime hooks: `FindDynamicShadowStart`, `AsanCheckDynamicRTPrereqs`, `AsanCheckIncompatibleRT`, `TryReExecWithoutASLR`, `HandleDlopenInit`.
- Thread and stack helpers: `CreateMainThread`, `PlatformUnpoisonStacks`, `UnpoisonStack`, `AsanTSDInit/Get/Set`, `PlatformTSDDtor`.
- Global registration support: `typedef void (*globals_op_fptr)(__asan_global *, uptr);`, `AsanApplyToGlobals`.
- Diagnostics and lifecycle: `AppendToErrorMessageBuffer`, `ShowStatsAndAbort`, `InstallAtExitCheckLeaks`, `InstallAtForkHandler`.
- Magic constants such as `kAsanHeapLeftRedzoneMagic`, `kAsanStackUseAfterScopeMagic`, `kAsanArrayCookieMagic`, and frame sentinels.

## Control flow
The header itself is declarative, but it centralizes the call graph used during runtime bootstrap and error handling. Many source files call into these declarations during initialization, allocator replacement, stack unpoisoning, signal handling, or shutdown. The `ASAN_ON_ERROR` macro provides a standardized optional callback invocation path for report finalization.

## Dependencies
- Includes flag definitions, the internal interface header, and sanitizer-common libc/common/stacktrace headers.
- Forward-declares `AsanThread` and imports `StackTrace`.
- Protected by a compile-time error that prevents the runtime from being instrumented by ASan itself.

## Integration points
- Shared across nearly every ASan runtime translation unit in this work item.
- Couples platform files (`asan_linux.cpp`, `asan_mac.cpp`, `asan_posix.cpp`, Windows sources) to common runtime code.
- Magic values defined here are consumed by poisoning and reporting code to classify shadow bytes.

## Risks
- Because it is a central header, seemingly small changes can trigger broad rebuilds or ABI drift inside the runtime.
- The compile-time non-instrumented requirement is essential; violating it would recurse through the sanitizer into itself.
- Some declarations are only implemented on certain platforms, so misuse outside guarded code can become link errors.

## Test/build signals
- Widespread inclusion means compilation quickly detects signature inconsistencies.
- The shadow magic constants are indirectly validated by poisoning/reporting tests that decode shadow bytes into bug classes.
