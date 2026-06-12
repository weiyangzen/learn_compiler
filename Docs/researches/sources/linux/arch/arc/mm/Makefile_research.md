# Research: sources/linux/arch/arc/mm/Makefile

## Purpose
Declares the ARC MM subsystem object composition for Kbuild.

## Important APIs/Data Structures
- Uses `obj-y` and `obj-$(CONFIG_HIGHMEM)` to describe always-built versus optional MM objects.

## Control Flow
- Always builds `extable.o`, `ioremap.o`, `dma.o`, `fault.o`, `init.o`, `tlb.o`, `tlbex.o`, `cache.o`, and `mmap.o`.
- Adds `highmem.o` when `CONFIG_HIGHMEM` is enabled.

## Dependencies
- Depends on the corresponding source files and the ARC MM configuration set.

## Integration Points
- This file is the build-time glue that ensures page-fault, TLB, cache, DMA, and highmem code are all linked into the ARC architecture image.

## Risks
- Small build-policy file, but omissions here remove entire architecture subsystems at link time.

## Test/Build Signals
- Successful Kbuild object generation for configured ARC MM features is the main signal.
- `CONFIG_HIGHMEM` should toggle presence of `highmem.o` only.
