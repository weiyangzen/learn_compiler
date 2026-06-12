# Research: sources/linux/kernel/bpf/percpu_freelist.c

## Purpose
This file implements a simple per-CPU freelist used by BPF maps. It spreads free nodes across CPU-local lists, uses raw resched-aware spinlocks per list, and provides IRQ-safe public push/pop wrappers.

## Important APIs/Data Structures
The implementation operates on `struct pcpu_freelist`, `struct pcpu_freelist_head`, and `struct pcpu_freelist_node` declared in the companion header. Public functions are `pcpu_freelist_init()`, `pcpu_freelist_destroy()`, `pcpu_freelist_push()`, `__pcpu_freelist_push()`, `pcpu_freelist_populate()`, `pcpu_freelist_pop()`, and `__pcpu_freelist_pop()`.

## Control Flow
Initialization allocates a per-CPU head, initializes each lock, and clears `first`. Populate divides a backing buffer evenly across possible CPUs and links nodes without locking before publication. Push first tries the current CPU list; if locking fails, it scans other CPUs until it can insert. The IRQ-safe wrapper disables interrupts around the non-IRQ version. Pop scans CPU lists starting at the current CPU, skips empty lists, locks a list, removes the first node if still present, and returns it.

## Dependencies
The file depends on per-CPU allocation, CPU masks, raw SMP CPU ID, local IRQ save/restore, and `rqspinlock_t` from `<asm/rqspinlock.h>`.

## Integration Points
BPF map implementations include and use this freelist for fixed pools of preallocated elements. The design supports BPF contexts where callers may need the `__pcpu_freelist_*` variants after already disabling interrupts.

## Risks
Callers must choose the correct IRQ-safe or IRQ-disabled variant. Push spins until some CPU lock is available, so pathological lock contention can delay progress. Populate assumes the buffer layout has `elem_size` spacing and that nodes are not visible concurrently.

## Test/Build Signals
Build signals include per-CPU and rqspinlock APIs. Runtime signals include BPF map preallocation tests, push/pop under CPU migration and IRQ-disabled contexts, empty-list behavior, and balanced node distribution after populate.
