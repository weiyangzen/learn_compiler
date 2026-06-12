# Research: sources/linux/drivers/gpu/drm/xe/xe_pagefault.c

## Purpose
`xe_pagefault.c` implements the consumer side of Xe device page fault handling. Producers parse hardware/firmware fault messages into `struct xe_pagefault`; this file queues them, services VM/VMA faults asynchronously, and acknowledges results back to the producer.

## Important APIs/Data Structures
- `xe_pagefault_init()` allocates a high-priority unbound workqueue and initializes multiple page fault queues.
- `xe_pagefault_handler()` enqueues producer-supplied faults in a reclaim-safe circular queue and schedules work.
- `xe_pagefault_reset()` squashes queued faults for a GT during reset.
- `struct xe_pagefault_queue` is a byte-addressed circular buffer protected by a spinlock and drained by a worker.
- Internal service helpers map ASID to VM, locate VMA, validate access, repin userptrs, migrate/validate BOs, rebind VMA mappings, or delegate CPU-address mirror faults to SVM.

## Control Flow
Initialization sizes queues from total EU count plus engine count, rounds to a power of two, and allocates queue memory with DRM-managed allocation. Producers call `xe_pagefault_handler()` from IRQ or process context; the handler chooses a queue by `asid % XE_PAGEFAULT_QUEUE_COUNT`, copies the fault if space remains, and queues work.

The worker pops faults until the queue is empty or a runtime threshold is exceeded. For each fault, it skips reset-squashed entries, services the fault, records failures on the VM, logs non-prefetch failures, increments invalid prefetch stats when appropriate, and calls the producer's `ack_fault()` callback with the result. Servicing resolves the VM from the USM ASID xarray, locks the VM for write, finds the VMA, checks read-only/write/atomic constraints, then either calls SVM page fault handling or validates/migrates and rebinds the VMA on the faulting tile.

## Dependencies
The file depends on Linux circular buffer helpers, DRM exec locking, Xe BO migration/validation, VM/VMA locking and lookup, SVM, GT topology/stats/logging, hardware engine class names, tracepoints, validation context retry helpers, workqueues, and producer callbacks from `xe_pagefault_types.h`.

## Integration Points
Hardware/FW page fault producers call `xe_pagefault_handler()` and supply `ack_fault()` operations. USM initialization calls `xe_pagefault_init()`. GT reset calls `xe_pagefault_reset()`. VM code stores failed faults for later reporting and provides ASID-to-VM mappings.

## Risks
Queue sizing is heuristic and includes a multiplier with a FIXME, so unexpected hardware fault bursts can still overflow. The queue stores full `struct xe_pagefault` objects in a byte buffer and relies on power-of-two entry sizing for wrap arithmetic. Fault service currently takes the VM write lock for simplicity. Producer private state must remain valid until `ack_fault()` is called. Purged/DONTNEED BO handling differs depending on scratch VM availability.

## Test/Build Signals
Build coverage checks USM, VM, BO, and producer type integration. Runtime signals include pagefault queue full warnings, VMA pagefault counters and KB stats, invalid prefetch counters, fault print logs, and producer ack outcomes.
