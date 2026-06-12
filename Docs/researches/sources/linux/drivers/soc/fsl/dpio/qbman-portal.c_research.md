# Research: sources/linux/drivers/soc/fsl/dpio/qbman-portal.c

## Purpose
Implements low-level QBMan software portal operations for DPAA2 DPIO: portal initialization, interrupts, management commands, enqueue/dequeue rings, buffer release/acquire, queue/channel control, queries, and IRQ coalescing.

## Important APIs/Data Structures
Core state is `struct qbman_swp`, defined in the header. Function pointers switch enqueue, pull, DQRR, and release implementations between direct and memory-backed portal modes. Descriptor types include enqueue, pull, release, acquire, alternate FQ state, CDAN control, FQ query, and BP query structures.

## Control Flow
`qbman_swp_init()` configures portal registers based on QMan revision, initializes rings and valid bits, and selects direct or memory-backed function implementations. Enqueue fills EQCR ring entries and updates valid bits/producer indexes. Pull dequeue submits VDQCR commands and marks volatile dequeue availability. DQRR readers consume valid entries, toggle ring valid bits, and free VDQ availability on final volatile results. Management helpers start/submit/poll commands for acquire, FQ state, CDAN, and queries.

## Dependencies
Depends on cache-enabled/cache-inhibited portal mappings, QMan revision values, DPAA2 frame/dequeue formats, DMA memory barriers, spinlocks, atomics, and MMIO accessors.

## Integration Points
Called by `dpio-service.c` for all DPAA2 IO runtime operations and by `dpio-driver.c` through `dpaa2_io_create()`. Header inline wrappers dispatch through function pointers initialized here.

## Risks
This file is highly hardware- and ordering-sensitive. Valid-bit toggling, ring masks, memory barriers, QMan revision selection, and reset-bug workaround must be exact. Function pointers are global, so mixed portal revisions would be risky if unsupported by platform assumptions.

## Test/Build Signals
Runtime tests include high-rate enqueue/dequeue, notification IRQs, volatile pulls, buffer release/acquire, and coalescing changes on QMan revisions below and above 5.0.
