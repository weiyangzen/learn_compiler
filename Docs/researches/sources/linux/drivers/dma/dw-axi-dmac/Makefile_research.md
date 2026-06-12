# Research: sources/linux/drivers/dma/dw-axi-dmac/Makefile

## Purpose
- Declares the build rule for the Synopsys DesignWare AXI DMA platform driver object.
- Connects the Kconfig symbol `CONFIG_DW_AXI_DMAC` to the single translation unit `dw-axi-dmac-platform.o`.

## Important APIs/Data Structures
- Uses the kernel kbuild `obj-$(CONFIG_...) += ...` convention rather than defining runtime APIs.
- The only material contract is the object mapping from `dw-axi-dmac-platform.c` to the final module or built-in object.

## Control Flow
- During kernel build evaluation, if `CONFIG_DW_AXI_DMAC` is enabled, kbuild schedules `dw-axi-dmac-platform.c` for compilation and linking.
- No runtime control flow exists in this file; all behavior is delegated to the compiled driver source.

## Dependencies
- Depends on the corresponding Kconfig entry enabling `CONFIG_DW_AXI_DMAC`.
- Assumes the source file and its headers compile within the DMA driver subtree.

## Integration Points
- Ties the AXI DMAC implementation into the Linux kernel build graph.
- A rename or split of the platform driver source would need a matching update here.

## Risks
- This file is tiny, but stale object names would silently break driver inclusion even if the source code remains correct.
- Build-system-only changes can be missed by runtime-focused review because failures appear only at compile or link time.

## Test/Build Signals
- Primary signal is whether enabling `CONFIG_DW_AXI_DMAC` produces the expected object/module.
- Kbuild or link failures around missing symbols in `dw-axi-dmac-platform.o` surface immediately through this mapping.
