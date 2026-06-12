# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_rtl_proc.cpp

## Purpose
This file manages `Processor` objects, which represent per-physical-thread runtime resources used by TSan independently of user-visible thread identity.

## Important APIs/Data Structures
The exported APIs are `ProcCreate`, `ProcDestroy`, `ProcWire`, and `ProcUnwire`. The key data structure is `Processor`, defined in `tsan_rtl.h`, which holds the currently wired `ThreadState`, allocator caches on non-Go builds, dense slab caches, sync caches, and deadlock detector physical-thread state.

## Control Flow
`ProcCreate` allocates zeroed internal memory, placement-news a `Processor`, starts allocator processor state on non-Go builds, creates a deadlock detector physical thread when enabled, and returns the processor. `ProcDestroy` requires the processor to be unwired, finishes allocator state, idles metadata caches, destroys deadlock detector state, destructs the object, and frees memory. Wire/unwire functions assert both sides match expected null/current ownership and update `thr->proc1` and `proc->thr`.

## Dependencies
The file depends on sanitizer placement new, `tsan_rtl.h`, `tsan_mman.h`, and `tsan_flags.h`.

## Integration Points
Runtime initialization creates a processor for the main thread. Platform code creates processors for GCD workers. Thread lifecycle code wires processors so memory access, allocation, metadata, and deadlock detector operations have per-thread caches.

## Risks
Processor ownership must remain one-to-one while wired. Destroying a processor that is still attached to a thread is guarded by checks. Missing allocator finish or metadata idle calls could leak cached state or leave stale sync metadata.

## Test/Build Signals
Signals include thread create/start/finish tests, deadlock detector enabled/disabled builds, allocator cache accounting, and checks that worker or special platform threads are wired before processing events.
