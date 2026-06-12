# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_uar.c

## Purpose
This file manages MTHCA user access region allocation. UARs expose doorbell pages to kernel or userspace, and this file also hooks UAR table setup to mem-free doorbell table initialization.

## Important APIs and Data Structures
Public functions are `mthca_uar_alloc()`, `mthca_uar_free()`, `mthca_init_uar_table()`, and `mthca_cleanup_uar_table()`. They operate on `struct mthca_uar`, setting its allocator `index` and page frame number `pfn`.

## Control Flow
Allocation takes an index from `dev->uar_table.alloc`, then computes the PFN from PCI BAR2 start shifted by `PAGE_SHIFT` plus the UAR index. Initialization creates the UAR allocator with reserved UARs plus one extra reserved slot, then initializes the mem-free kernel DB table. Cleanup tears down the DB table and allocator.

## Dependencies
The file depends on `mthca_dev.h`, `mthca_memfree.h`, PCI resource helpers, and page-shift definitions.

## Integration Points
Provider ucontext allocation uses `mthca_uar_alloc()` and exposes the PFN through `mthca_mmap_uar()`. Kernel QP/CQ/SRQ doorbell allocation uses the driver UAR and DB table initialized here.

## Risks
PFN calculation assumes BAR2 is the UAR aperture and each UAR is one page. If DB-table init fails, allocator cleanup must run to avoid leaving the table partially active. The cleanup comment notes no active-allocation check.

## Test and Build Signals
Runtime signals include successful userspace UAR mmap, kernel object creation using driver doorbells, and clean ucontext/device teardown. Build coverage comes from provider ucontext and mem-free object paths.
