# Research: sources/linux/drivers/soc/fsl/dpio/dpio-service.c

## Purpose
Provides the exported DPAA2 IO service API used by DPAA2 object drivers for notifications, enqueue/dequeue, buffer pool operations, queue/buffer queries, and IRQ coalescing.

## Important APIs/Data Structures
`struct dpaa2_io` wraps a DPIO descriptor, QBMan portal, service lists, locks, and DIM state. `struct dpaa2_io_store` owns DMA-mapped dequeue-result storage. Global `dpio_by_cpu[]` and `dpio_list` implement service selection.

## Control Flow
`dpaa2_io_create()` initializes a QBMan portal, enables DQRR interrupts, optional push dequeue, and registers the service globally. Runtime calls select a service by explicit handle, desired CPU, current CPU, or round-robin list. IRQ handling drains DQRR entries and invokes notification callbacks. Store APIs allocate DMA storage and parse pull-dequeue results. Coalescing APIs program QBMan interrupt moderation and optionally update Net DIM samples.

## Dependencies
Depends on `qbman-portal` command helpers, `soc/fsl/dpaa2-io.h` data types, DMA mapping, device links, spinlocks, IRQ return types, and DIMLIB.

## Integration Points
Exported symbols are consumed by DPAA2 Ethernet and other MC object drivers. Registration supplies `dpio_id` and `qman64` context values for MC attachment commands.

## Risks
Service selection can return `-ENODEV` when no DPIO is available for a CPU. Management commands are serialized by `lock_mgmt_cmd`, while notifications use a separate list lock. `dpaa2_io_down()` frees the service object but does not call `qbman_swp_finish()`, so lifetime assumptions should be checked against existing ownership.

## Test/Build Signals
Functional signals include notification callbacks firing from DQRR, successful enqueue/pull/acquire/release calls, and valid IRQ coalescing changes. Build requires DPIO and DIM support selected by Kconfig.
