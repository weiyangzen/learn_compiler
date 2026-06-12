# Research: sources/linux/drivers/gpu/drm/xe/xe_pagefault_types.h

## Purpose
`xe_pagefault_types.h` defines the shared page fault message and queue structures used between hardware/firmware producers and the Xe software consumer.

## Important APIs/Data Structures
- `enum xe_pagefault_access_type` encodes read, write, and atomic accesses.
- `enum xe_pagefault_type` encodes not-present, write violation, and atomic violation fault classes.
- `struct xe_pagefault_ops` currently provides `ack_fault()` for producer acknowledgment.
- `struct xe_pagefault` is a compact fault record with consumer-visible address, ASID, access/prefetch bits, fault type/level, engine identity, and producer-private state including original message dwords.
- Bit masks such as `XE_PAGEFAULT_ACCESS_TYPE_MASK`, `XE_PAGEFAULT_ACCESS_PREFETCH`, `XE_PAGEFAULT_TYPE_LEVEL_NACK`, `XE_PAGEFAULT_LEVEL_MASK`, and `XE_PAGEFAULT_TYPE_MASK` define packed fields.
- `struct xe_pagefault_queue` stores the circular buffer, byte size, head/tail offsets, spinlock, and worker.

## Control Flow
Producers fill `struct xe_pagefault` without allocating in constrained contexts, then submit it through `xe_pagefault_handler()`. The consumer copies records into a queue, processes them later, and calls `pf->producer.ops->ack_fault()` with success or error. Reset can null the `gt` pointer of queued records to squash them.

## Dependencies
The header includes Linux workqueue support and forward-declares `xe_gt` and `xe_pagefault`. It relies on shared bit macros available through included kernel headers in users of this type.

## Integration Points
Used by producer code that parses hardware/FW page fault messages and by `xe_pagefault.c` consumer code. VM/USM code consumes the consumer fields to service faults and report failures.

## Risks
The struct is intended to remain carefully sized for queue storage; adding fields can change queue memory pressure and alignment assumptions. Consumer code must not inspect producer-private fields except through operations. Packed fault/access fields must be encoded consistently by all producers.

## Test/Build Signals
Compile coverage catches struct and mask usage drift. Runtime validation comes from successful producer ack, correct fault classification, and absence of page fault queue overflows.
