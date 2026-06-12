# Research: sources/gcc/libsanitizer/tsan/tsan_rtl.cpp

## Purpose
This is the main TSan runtime implementation file. It owns global runtime initialization/finalization, slot and trace-part management, shadow reset/flush behavior, shadow mapping maintenance, background profiling/flush threads, fatal-signal integration, fork handling, and several test/debug entry points.

## Important APIs/data structures
- Global state includes `ctx`, `on_initialize`, `on_finalize`, `is_initialized`, `ready_to_symbolize`, and `__tsan_resumed`.
- Trace management is centered on `TracePartAlloc`, `TracePartFree`, `TraceResetForTesting`, `TraceSwitchPart`, and `TraceSwitchPartImpl`.
- Slot lifecycle is handled by `FindSlotAndLock`, `SlotAttachAndLock`, `SlotDetach`, `SlotLock`, `SlotUnlock`, and reset helpers `DoResetImpl`, `DoReset`, and `FlushShadowMemory`.
- `Context::Context`, `TidSlot::TidSlot`, and `ThreadState::ThreadState` provide the core runtime object construction path.
- Background maintenance includes `MemoryProfiler`, `InitializeMemoryProfiler`, `BackgroundThread`, `StartBackgroundThread`, and `StopBackgroundThread`.
- Address-space maintenance includes `DontNeedShadowFor`, `UnmapShadow`, `MapShadow`, and `IsValidMmapRange`.
- Process lifecycle logic includes `Initialize`, `MaybeSpawnBackgroundThread`, `Finalize`, `ForkBefore`, `ForkParentAfter`, `ForkChildAfter`, `GrowShadowStack`, `ThreadIgnoreBegin/End`, `ThreadIgnoreSyncBegin/End`, and `CheckUnwind`.

## Control flow
The main startup path is `Initialize`. It sets the tool name, parses options, creates `ctx`, initializes flags and platform state, optionally installs the deadlock detector, creates and wires the first `Processor`, initializes interceptors, platform support, shadow memory, suppressions, and symbolization hooks, then creates and starts the main TSan thread context. Once running, instrumented threads acquire slots and trace parts to record events. Periodic maintenance can reset shadow state or flush symbolizer caches via the background thread. Fork handling brackets `fork()` with explicit state transitions, and finalization stops background work and runs user or weak finalization hooks.

## Dependencies
This file depends on nearly every core subsystem: sanitizer atomics, symbolizer, stack depot, file I/O, the TSan allocator and memory manager, platform hooks from `tsan_platform.h`, suppressions, symbolization helpers, and optionally UBSan initialization.

## Integration points
It is the implementation side of many declarations in `tsan_rtl.h`. Platform files plug into it via `InitializePlatformEarly`, `InitializePlatform`, `WriteMemoryProfile`, and shadow/TLS helpers. `tsan_rtl_access.cpp` and `tsan_rtl_mutex.cpp` depend on the slot, trace, and thread state machinery defined here. The preinit hook in `tsan_preinit.cpp` eventually reaches `Initialize`, and assembly setjmp interceptors depend on state that this file initializes.

## Risks
This file concentrates most global invariants. Mistakes in slot ownership, epoch resets, trace-part recycling, or fork transitions can cause missed races, false positives, deadlocks, or memory corruption across the entire tool. The reset logic explicitly documents unavoidable tradeoffs around false spurious-race filtering. Background maintenance is also concurrency-sensitive because it touches shadow memory and symbolizer state while other threads run.

## Test/build signals
There are many explicit fatal messages and `CHECK`/`DCHECK` guards, which act as strong runtime correctness signals. Build-time behavior is split by `SANITIZER_GO`, `SANITIZER_APPLE`, `SANITIZER_WINDOWS`, `TSAN_CONTAINS_UBSAN`, and debug-output macros. The presence of test-only helpers like `TraceResetForTesting` and `__tsan_testonly_shadow_stack_current_size` indicates this file participates directly in runtime test coverage.
