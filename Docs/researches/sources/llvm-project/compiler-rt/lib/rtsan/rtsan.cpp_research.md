# Research: sources/llvm-project/compiler-rt/lib/rtsan/rtsan.cpp

## Purpose
Implements RTSan's public runtime entry points, one-time initialization, violation handling, diagnostics dispatch, stack de-duplication, suppression checks, and halt/statistics behavior.

## Important APIs/Data Structures
Exports `__rtsan_init`, `__rtsan_ensure_initialized`, `__rtsan_is_initialized`, `__rtsan_realtime_enter`, `__rtsan_realtime_exit`, `__rtsan_disable`, `__rtsan_enable`, `__rtsan_notify_intercepted_call`, and `__rtsan_notify_blocking_call`. Internal state uses `InitializationState`, `StaticSpinMutex`, `atomic_uint8_t rtsan_initialized`, `StackDepotHandle`, `DiagnosticsInfo`, and per-thread `Context`.

## Control Flow
Initialization moves from uninitialized to initializing to initialized, sets the sanitizer tool name, initializes flags, platform state, interceptors, suppressions, and optional exit statistics. `__rtsan_ensure_initialized` fast-paths initialized state and otherwise serializes initialization with a spin mutex. Real-time and bypass APIs update the current thread context. Interceptor notifications avoid checks during initialization, ensure initialization, capture caller PC/BP, and call `ExpectNotRealtime`; violations increment counters, deduplicate stacks through StackDepot, print diagnostics under `ScopedErrorReportLock`, and optionally die with stats.

## Dependencies
Depends on RTSan assertion/context/diagnostic/flag/interceptor/stats/suppression modules and sanitizer_common atomic, mutex, platform, and stack depot facilities.

## Integration Points
Compiler instrumentation calls realtime enter/exit. Interceptors call notification APIs. `rtsan_preinit.cpp` can call `__rtsan_init` very early, while tests and runtime code can force lazy initialization through `__rtsan_ensure_initialized`.

## Risks
`__rtsan_init` checks for uninitialized state, so accidental direct double initialization aborts. Suppressing equal stacks depends on StackDepot use count semantics. Notifications during initialization are ignored to avoid recursion, which can hide early calls. Context depth underflow is not guarded in this file.

## Test/Build Signals
Functional RTSan tests exercise realtime enter/exit, disable/enable, and death-on-unsafe-call behavior. Interceptor tests validate notification paths, while stats and diagnostic output are indirectly tested through expected exit code and message substrings.

