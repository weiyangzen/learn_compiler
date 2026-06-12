# Research: sources/linux/drivers/infiniband/hw/erdma/Makefile

## Purpose
This Makefile defines how the ERDMA driver object is built when `CONFIG_INFINIBAND_ERDMA` is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_INFINIBAND_ERDMA) := erdma.o` ties the Kconfig symbol to the final driver object.
- `erdma-y` lists the component objects: `erdma_cm.o`, `erdma_main.o`, `erdma_cmdq.o`, `erdma_cq.o`, `erdma_verbs.o`, `erdma_qp.o`, and `erdma_eq.o`.

## Control Flow
There is no runtime control flow. Kbuild compiles each listed source into an object and links them into `erdma.o` according to the selected Kconfig mode.

## Dependencies
- Depends on the Kbuild infrastructure and `CONFIG_INFINIBAND_ERDMA`.
- The object list references `erdma_verbs.o`, which provides many RDMA verbs used by the files in this work item but is not itself part of this assigned source list.

## Integration Points
- Connects the build products from CM, main PCI setup, command queue, CQ, QP, EQ, and verbs code into one driver.
- The final object exports module init/exit paths from `erdma_main.c`.

## Risks
- Omitting a required object leads to unresolved symbols at link time.
- Adding an object here without a matching source file or Kconfig dependency breaks the ERDMA build.

## Test/Build Signals
- `make M=drivers/infiniband/hw/erdma` or full kernel builds should compile and link `erdma.o` when the config is enabled.
- Link errors identify mismatches between this object list and cross-file symbol usage.
