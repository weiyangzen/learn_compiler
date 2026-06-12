# Research: sources/linux/drivers/infiniband/hw/ocrdma/Makefile

## Purpose
This Makefile defines how the OCRDMA driver is compiled and linked within the kernel tree.

## Important APIs and Data Structures
`ccflags-y` adds the Emulex benet include path. `obj-$(CONFIG_INFINIBAND_OCRDMA)` selects `ocrdma.o`. `ocrdma-y` lists component objects: main, verbs, hardware, address handle, and stats.

## Control Flow
When `CONFIG_INFINIBAND_OCRDMA` is enabled, Kbuild links the listed component objects into `ocrdma.o`. The include path lets OCRDMA include shared Emulex network-driver headers such as `be_roce.h`.

## Dependencies
The file depends on Kbuild conventions, the Kconfig symbol, and source files in this directory plus headers under `drivers/net/ethernet/emulex/benet`.

## Integration Points
`ocrdma_ah.o` is included here, making the AH implementation in this work item part of the final module. The Makefile is selected by the parent InfiniBand hardware Makefile when this directory is traversed.

## Risks
Dropping the benet include path would break shared NIC/RDMA header inclusion. Omitting an object from `ocrdma-y` would silently remove provider functionality at link time.

## Test and Build Signals
Run a kernel build with `CONFIG_INFINIBAND_OCRDMA=m` and confirm `ocrdma_main.o`, `ocrdma_verbs.o`, `ocrdma_hw.o`, `ocrdma_ah.o`, and `ocrdma_stats.o` link into `ocrdma.ko`.
