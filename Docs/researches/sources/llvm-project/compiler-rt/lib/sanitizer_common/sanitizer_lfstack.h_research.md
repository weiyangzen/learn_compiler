# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_lfstack.h

## Purpose
`sanitizer_lfstack.h` provides a small lock-free LIFO stack template for sanitizer runtime internals. It is designed for nodes that remain mapped for the lifetime of stack participation.

## Important APIs/Data Structures
`LFStack<T>` stores a packed atomic `head_` containing a pointer and ABA counter. `T` must have a `T *next` field. Public operations are `Clear`, `Empty`, `Push`, and `Pop`, plus exposed constants for counter and pointer masks.

## Control Flow
`Push` repeatedly loads the packed head, links the new node to the current pointer, increments the counter portion, and compare-exchanges with release ordering. `Pop` loads with acquire ordering, returns null on empty, reads the next pointer, and compare-exchanges the packed head to the next node.

## Dependencies
The header includes `sanitizer_internal_defs.h`, `sanitizer_common.h`, and `sanitizer_atomic.h`. It depends on sanitizer atomic compare-exchange and word-size selection through `FIRST_32_SECOND_64`.

## Integration Points
Runtime allocators and metadata caches can use this stack for low-level freelists where taking a mutex is undesirable. The no-unmap requirement fits long-lived sanitizer memory pools.

## Risks
The ABA counter uses high pointer bits, so it depends on pointer address-space assumptions. Nodes must not be unmapped while reachable or recently popped by concurrent code. The counter is incremented on push but not on pop in this implementation, so consumers should not treat it as a general-purpose ABA solution beyond the intended sanitizer use.

## Test/Build Signals
Tests should cover single-thread push/pop order, empty behavior, `Clear`, concurrent push/pop stress, and pointer packing on 32-bit and 64-bit targets.
