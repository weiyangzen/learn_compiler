# Research: sources/linux/drivers/infiniband/hw/vmw_pvrdma/pvrdma_doorbell.c

## Purpose
This file manages User Access Region allocation for PVRDMA doorbells. UAR pages are MMIO pages used by kernel and userspace contexts to notify the device about CQ and QP activity.

## Important APIs/Data Structures
Public APIs are `pvrdma_uar_table_init()`, `pvrdma_uar_table_cleanup()`, `pvrdma_uar_alloc()`, and `pvrdma_uar_free()`. The implementation uses `struct pvrdma_id_table` inside `dev->uar_table`, a bitmap of allocated UAR indices, generation/top bits, and `struct pvrdma_uar_map` fields `index` and `pfn`.

## Control Flow
Initialization verifies `max_uar` is a power of two, sets table bounds/mask, allocates a bitmap, and reserves UAR index 0 for the device/driver. Allocation finds a zero bit starting at `last`, wraps if necessary while updating `top`, sets the bit, combines the object index with generation bits, and computes the PFN from BAR2 plus the index. Free masks the index back into table range, clears the bit, updates `last`, and advances generation state.

## Dependencies
It depends on Linux bitmap helpers, PCI resource addresses, spinlocks, and PVRDMA capability data from the device shared region.

## Integration Points
Probe initializes the table after device activation setup. `pvrdma_alloc_ucontext()` allocates UARs for user contexts, and `pvrdma_mmap()` maps those PFNs into userspace. Kernel doorbells use `dev->driver_uar`.

## Risks
`max_uar` must be a power of two and nonzero. Incorrect generation/index handling can alias stale UAR handles. UAR PFN calculation assumes the BAR2 UAR aperture is linearly page-indexed.

## Test/Build Signals
Runtime signals are successful probe, repeated user context allocate/deallocate cycles, correct mmap of one-page UARs, and no `-ENOMEM` until the advertised UAR capacity is exhausted.
