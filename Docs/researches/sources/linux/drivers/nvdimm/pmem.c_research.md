# Research: sources/linux/drivers/nvdimm/pmem.c

## Purpose
`pmem.c` is the persistent memory block and DAX driver for NVDIMM namespaces. It maps pmem resources, attaches gendisks, handles direct-access operations, manages badblocks/poison recovery, and probes raw, BTT, PFN, and DAX namespace personalities.

## Important APIs/Data Structures
- `struct pmem_device` is defined in `pmem.h` and stores resource mapping, badblocks, DAX device, disk, and `dev_pagemap`.
- Block path: `pmem_submit_bio()`, `pmem_do_read()`, `pmem_do_write()`, and `pmem_fops`.
- DAX path: `__pmem_direct_access()`, `pmem_dax_zero_page_range()`, `pmem_recovery_write()`, and `pmem_dax_ops`.
- Driver lifecycle: `nd_pmem_probe()`, `nd_pmem_remove()`, `nd_pmem_shutdown()`, and `nd_pmem_notify()`.

## Control Flow
Probe obtains the namespace, checks for BTT/PFN/DAX metadata personalities, and falls back to a raw pmem disk. Disk attach enables namespace access temporarily, optionally sets up PFN metadata, reserves the memory resource, chooses `devm_memremap_pages()` or `devm_memremap()`, initializes badblocks, allocates a DAX host, adds the gendisk, and installs cleanup actions. I/O paths translate sectors to pmem offsets, reject or clear poisoned ranges, copy with machine-check-safe reads and flushcache writes, and perform region flushes for preflush/FUA.

## Dependencies
The file depends on block layer and blk-mq, DAX core, libnvdimm namespace helpers, badblocks, memremap/dev_pagemap, architecture pmem flush APIs, cache invalidation, and PFN/BTT/DAX metadata helpers.

## Integration Points
The NVDIMM region driver discovers namespace children that bind to `nd_pmem_driver`. `region_devs.c` provides flush and persistence semantics. Filesystems use the exported DAX operations through the allocated DAX device.

## Risks
Poison recovery has strict page-alignment requirements and must keep badblock state synchronized with sysfs. Persistence guarantees depend on architecture flush support and region flush hints; otherwise the driver warns and disables FUA. The local source shows duplicated lines near DAX error handling, which should be verified by compiling.

## Test/Build Signals
Signals include successful `nd_pmem` module build, namespace-to-disk creation, DAX mount/direct-access tests, preflush/FUA persistence tests, poison injection and recovery-write behavior, badblocks sysfs notifications, and read-only-region revalidation.
