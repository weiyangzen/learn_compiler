# Research: sources/linux/arch/x86/kernel/pmem.c

## Purpose
This file is a lightweight autoload trigger for legacy E820 persistent-memory ranges. It does not implement pmem itself; it creates a platform device only if the E820/IOMEM tree says such ranges exist.

## Important APIs/Data Structures
`register_e820_pmem()` is the only meaningful entry point and runs as a `device_initcall`. The helper `found()` is a predicate callback for `walk_iomem_res_desc()`.

## Control Flow
`register_e820_pmem()` scans the I/O memory resource tree for `IORES_DESC_PERSISTENT_MEMORY_LEGACY` RAM ranges. If no such range exists, it exits quietly. If one does exist, it allocates and adds an `"e820_pmem"` platform device so the real driver in `drivers/nvdimm/e820.c` can bind.

## Dependencies
It depends on the generic resource-walking API, platform device core, and the nvdimm E820 driver existing elsewhere in the tree.

## Integration Points
This is the bridge between x86 firmware memory discovery and the nvdimm subsystem’s legacy E820-pmem implementation.

## Risks
The file assumes the IOMEM descriptors are trustworthy. It also does not do much error handling beyond returning `platform_device_add()` failures, because all real policy lives in the downstream driver.

## Test/Build Signals
Runtime confirmation is the presence of an `e820_pmem` platform device only on machines that actually advertise the legacy persistent-memory descriptor.
