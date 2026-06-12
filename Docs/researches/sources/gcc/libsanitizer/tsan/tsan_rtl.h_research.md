# Research: sources/gcc/libsanitizer/tsan/tsan_rtl.h

## Purpose
This header is the internal contract for the TSan runtime. It defines the major runtime data structures, allocator selection, reporting builders, thread/slot abstractions, synchronization APIs, tracing primitives, and most internal function declarations used across the runtime.

## Important APIs/data structures
- Allocator configuration is selected through `AP32` or `AP64`, `PrimaryAllocator`, `Allocator`, and `AllocatorCache`.
- `JmpBuf` stores runtime bookkeeping for setjmp/longjmp interactions.
- `Processor` models a physical execution resource and owns allocator caches, dense-slab caches, and optional deadlock-detector physical-thread state.
- `TidSlot` stores logical slot id, epoch, owning `ThreadState`, and a journal used for stack restoration.
- `ThreadState` is the central per-thread runtime object containing fast-state bits, trace position, vector clock, ignore flags, mutex set, TLS/stack metadata, processor wiring, signal state, and last-sleep synchronization state.
- `ThreadContext` extends the sanitizer thread registry with TSan-specific creation stacks, sync clock, and per-thread event `Trace`.
- `Context` aggregates global runtime state: meta map, report locks, thread registry, deadlock detector, flags, slots, trace-part recycle queues, and optional Go shadow bounds.
- Reporting helpers `ScopedReportBase` and `ScopedReport` expose `AddMemoryAccess`, `AddStack`, `AddThread`, `AddMutex`, `AddLocation`, `AddSleep`, and `SymbolizeStackElems`.
- Convenience/runtime primitives include `SlotLocker`, `SlotUnlocker`, `LazyInitialize`, `TraceAcquire`, `TraceRelease`, `TraceEvent`, `FuncEntry`, and `FuncExit`.

## Control flow
Most runtime files include this header and operate through its abstractions rather than raw globals. Instrumented callbacks first `LazyInitialize`, then interact with `ThreadState`, slots, clocks, and trace helpers declared here. Report producers build a `ReportDesc` through `ScopedReportBase`, platform layers call lifecycle functions declared here, and access/mutex code use the inlined tracing helpers on their hot paths.

## Dependencies
The header depends on the full set of sanitizer common primitives plus many TSan-specific headers: flags, ignore sets, memory manager, mutex set, report schema, shadow encoding, stack tracing, synchronization metadata, trace encoding, and vector clocks.

## Integration points
Every listed runtime implementation file includes this header. `tsan_platform.h` plugs in via address conversion and platform hooks. The access and mutex translation units implement many of the declarations. Assembly interceptors indirectly depend on types like `ThreadState` and `JmpBuf` through C++ entry points declared here.

## Risks
This header carries a large amount of inline logic and shared invariants, especially around tracing and `ThreadState` layout. Small field or helper changes can have cross-file performance and correctness consequences. Because some members are touched before constructors run, initialization ordering is delicate and documented in comments.

## Test/build signals
The file enforces 64-bit-only support with a top-level `#error`. Many sections are split on `SANITIZER_GO`, `SANITIZER_APPLE`, architecture macros, and debug mode, which is a strong signal that tests need to cover multiple build matrices. The heavy use of inlining, thread-safety annotations, and comments about hot-path performance also signals that this header is performance critical, not just declarative.
