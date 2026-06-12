# Research: sources/linux/kernel/bpf/percpu_freelist.h

## Purpose
This header defines the per-CPU freelist data structures and function prototypes used by BPF map implementations that maintain pools of reusable nodes.

## Important APIs/Data Structures
`struct pcpu_freelist_head` contains a `first` node pointer and an `rqspinlock_t`. `struct pcpu_freelist` contains a per-CPU pointer to heads. `struct pcpu_freelist_node` contains the embedded `next` pointer. The header declares IRQ-safe `pcpu_freelist_push()` and `pcpu_freelist_pop()`, IRQ-disabled `__pcpu_freelist_push()` and `__pcpu_freelist_pop()`, population, initialization, and destruction functions.

## Control Flow
There is no executable flow in the header, but the comments define the calling contract: public variants save/restore IRQ state, while double-underscore variants only take spin locks and require the caller to have disabled interrupts.

## Dependencies
The header depends on Linux spinlock and per-CPU declarations plus `rqspinlock_t`.

## Integration Points
BPF maps include this header when they need a reusable per-CPU element pool. The node type is intentionally minimal so it can be embedded at the start of larger map element objects.

## Risks
The key risk is contract misuse: calling `__pcpu_freelist_*` without IRQs disabled can race with interrupt-context access. Structure layout changes can break users that embed `pcpu_freelist_node` into allocation buffers.

## Test/Build Signals
Build signals are include compatibility with BPF map C files. Runtime coverage comes through the companion implementation and map tests that use per-CPU freelists.
