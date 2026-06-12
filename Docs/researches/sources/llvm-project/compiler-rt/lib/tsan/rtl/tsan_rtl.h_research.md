# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_rtl.h

## Purpose
This is the main internal TSan runtime header. It defines core runtime state, allocator selection, thread and processor models, global context, report-building helpers, trace APIs, memory access APIs, thread/fiber lifecycle APIs, mutex/synchronization APIs, and inline hot paths for function entry/exit and lazy initialization.

## Important APIs/Data Structures
Important structures include `Processor`, `JmpBuf`, `TidSlot`, `ThreadState`, `ThreadContext`, `RacyStacks`, `RacyAddress`, `FiredSuppression`, and `Context`. The header declares `ScopedReportBase`, `ScopedReport`, `SlotLocker`, `SlotUnlocker`, allocator types, `MemoryAccess`, `MemoryAccessRange`, `TraceEvent`, `TryTraceFunc`, `FuncEntry`, `FuncExit`, thread APIs, mutex APIs, `Acquire`/`Release` variants, and shadow reset helpers.

## Control Flow
Inline control flow emphasizes hot paths. `LazyInitialize` calls `Initialize` only when preinit is unavailable or shared-library mode requires it. `TraceAcquire` checks whether the current trace part has room, while `TraceEvent` switches parts on failure. `FuncEntry` and `FuncExit` trace function events and maintain the per-thread shadow stack. `SlotLocker`/`SlotUnlocker` enforce epoch-slot locking discipline.

## Dependencies
The header depends on sanitizer allocator, asm, common, deadlock detector, libignore, suppressions, thread registry, vector, and many TSan internal headers for flags, mman, platform mappings, reports, shadow encoding, stacks, sync metadata, trace, and vector clocks.

## Integration Points
Nearly every TSan runtime implementation file includes this header. Compiler-generated instrumentation reaches the memory access and function entry/exit entry points declared here, while interceptors use thread, mutex, synchronization, allocator, and report APIs.

## Risks
Because this header contains hot inline code and global runtime contracts, small changes can affect performance, ABI, initialization order, and race detection semantics. `ThreadState` lives in TLS and has fields accessed before construction, so layout and zero-initialization assumptions are critical.

## Test/Build Signals
Signals include all TSan runtime builds, compiler instrumentation ABI tests, thread lifecycle tests, trace restoration tests, function stack tests, deadlock detector builds, and performance-sensitive memory access benchmarks.
