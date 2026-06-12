# Research: sources/linux/include/linux/irq_work_types.h

## Purpose
This header contains the bare `struct irq_work` type definition shared by irq_work users and lower-level code.

## Important APIs and Data Structures
`struct irq_work` stores a `struct __call_single_node node`, a callback `func`, and an `rcuwait irqwait` used for synchronization. No functions are declared here.

## Control Flow
The structure is initialized and manipulated by the APIs in `linux/irq_work.h`; this file only provides the storage layout.

## Dependencies
It depends on SMP call-single node types and generic Linux types. The `rcuwait` member is forward-used through initialization helpers in `irq_work.h`.

## Integration Points
It is included by code that needs to embed `struct irq_work` without pulling in all irq_work helper declarations.

## Risks
Changing the layout affects all embedded irq_work users and the atomic state machine encoded in the call-single node flags.

## Test/Build Signals
Build coverage should include every subsystem embedding `struct irq_work`. Runtime validation comes indirectly through irq_work queueing and synchronization tests.
