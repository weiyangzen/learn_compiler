# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_rtl.cpp

## Purpose
This is the main TSan runtime implementation file for initialization, global context construction, trace-part lifecycle, shadow reset, slot management, memory profiling background work, fork handling, shadow mapping helpers, and shutdown.

## Important APIs/Data Structures
Global state includes `ctx_placeholder`, `Context *ctx`, `is_initialized`, and hook pointers `on_initialize`/`on_finalize`. Key functions include `Initialize`, `Finalize`, `TracePartAlloc`, `DoReset`, `SlotAttachAndLock`, `SlotLock`, `TraceSwitchPart`, `MapShadow`, `UnmapShadow`, `DontNeedShadowFor`, `MaybeSpawnBackgroundThread`, `ForkBefore`, `ForkParentAfter`, `ForkChildAfter`, `CurrentStackId`, and ignore-scope operations.

## Control Flow
`Initialize` is guarded by `is_initialized`, creates `Context`, parses `TSAN_OPTIONS` or `GORACE`, runs platform early init, allocator/interceptor/platform/shadow setup, creates and starts the main TSan thread, initializes symbolization/suppressions/libignore, optionally starts background profiling, and calls external initialize hooks. Trace writing uses fixed-size `TracePart` chunks; `TraceSwitchPartImpl` allocates or recycles a part, restores current stack and held mutexes at the part head, and updates trace position. `DoReset` locks all slots, recycles trace parts, resets slot epochs/journals, remaps shadow, resets metadata clocks, and clears spurious-race state.

## Dependencies
The file depends on sanitizer atomics, file APIs, symbolizer, StackDepot, UBSan plugin initialization, TSan allocator/mman/platform/suppressions/symbolize code, and the declarations in `tsan_rtl.h`.

## Integration Points
Preinit and lazy initialization reach `Initialize`. Access and mutex paths write trace events and use slot locks from this file. POSIX and platform code provide memory layout and shadow mapping hooks. External front ends can override or install initialize/finalize hooks.

## Risks
Slot and trace management is concurrency-sensitive and tied to epoch overflow/reset behavior. Fork handling deliberately suppresses reports after multithreaded fork to survive until exec. Background memory flushing can discard history and affect report quality. Startup order is fragile because interceptors and symbolization may run before full initialization.

## Test/Build Signals
Signals include sanitized program startup/shutdown, `stop_on_start`, memory profiling, background flush options, fork tests, shadow reset tests, trace history restoration, and debug deadlock-check metadata consistency.
