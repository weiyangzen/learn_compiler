# Research: sources/linux/drivers/dma/xilinx/Makefile

## Purpose
This file is the build-system entry point for Xilinx/AMD DMA drivers under `drivers/dma/xilinx/`. It maps kernel configuration symbols to object files so the right controller implementations are compiled into the kernel or module set.

## Important APIs/data structures
- `obj-$(CONFIG_XILINX_DMA) += xilinx_dma.o`
- `obj-$(CONFIG_XILINX_XDMA) += xdma.o`
- `obj-$(CONFIG_XILINX_ZYNQMP_DMA) += zynqmp_dma.o`
- `obj-$(CONFIG_XILINX_ZYNQMP_DPDMA) += xilinx_dpdma.o`

These are not runtime APIs, but they are the build contract linking Kconfig selections to concrete driver objects.

## Control flow
Kbuild evaluates each `CONFIG_*` symbol during the kernel build. When a symbol is enabled, the corresponding object is added to the built objects for this directory. For this work item, the main relevance is that `CONFIG_XILINX_XDMA` is the gate that causes `xdma.c` and its included headers to participate in the build.

## Dependencies
- Kbuild infrastructure.
- Matching Kconfig entries elsewhere in the kernel tree.
- Source files in the same directory such as `xdma.c`.

## Integration points
- Determines whether the AMD/Xilinx XDMA driver is compiled at all.
- Sits alongside other Xilinx DMA families, indicating `xdma.c` is one peer driver rather than a shared library file.

## Risks
- A missing or incorrect `CONFIG_XILINX_XDMA` selection prevents the XDMA driver from being built even if the source is correct.
- Because this file is declarative and short, integration errors usually come from mismatched Kconfig names or renamed object files elsewhere.

## Test/build signals
- Primary build signal: enabling `CONFIG_XILINX_XDMA` should produce `xdma.o`.
- Secondary build signal: failures in `xdma.c` or `xdma-regs.h` only surface if this Makefile path pulls them into the build.
