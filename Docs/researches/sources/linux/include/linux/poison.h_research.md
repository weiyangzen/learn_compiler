# Research: sources/linux/include/linux/poison.h

## Purpose
Provides poison pointer and byte constants used by kernel debug code to expose use-after-free, uninitialized use, list misuse, and subsystem-specific stale references.

## Important APIs/data structures
This header contains macros rather than functions. It defines poisoned pointer values such as `LIST_POISON1`, `LIST_POISON2`, `TIMER_ENTRY_STATIC`, `TAIL_MAPPING`, `MUTEX_POISON_WW_CTX`, `SKB_LIST_POISON_NEXT`, `NET_PTR_POISON`, `BPF_PTR_POISON`, `VFS_PTR_POISON`, `STACK_DEPOT_POISON`, and `IO_URING_PTR_POISON`. It also defines byte patterns such as `PAGE_POISON`, `SLUB_RED_*`, `POISON_INUSE`, `POISON_FREE`, `POISON_END`, and pool/journal/key poison values.

## Control flow
Allocators, list code, timers, and subsystems write these values during free, debug initialization, or invalidation. Later accidental dereference or validation detects the poison.

## Dependencies
The values are offset by `POISON_POINTER_DELTA`, usually supplied by architecture configuration.

## Integration points
Memory allocators, list debugging, timer debugging, networking, BPF, VFS, stack depot, io_uring, journal code, and mutex debugging share this convention.

## Risks
Values must remain invalid and recognizable across architectures. Changing constants can affect diagnostics, crash signatures, or tooling assumptions.

## Test/build signals
Build debug allocator/list configurations. Runtime signals are early faults at poison addresses and memory dumps containing the documented poison byte patterns.
