# Research: sources/linux/arch/powerpc/include/asm/swiotlb.h

## Purpose
PowerPC SWIOTLB control declarations, flags, and the 4G-detection hook used by DMA setup code.

## Important APIs/Data Structures
Key callable entry points include `swiotlb_detect_4g`. Important compile-time constants/macros include `__ASM_SWIOTLB_H`. Its direct include surface ties it to `linux/swiotlb.h`.

## Control Flow
Platform code uses these declarations as the spine of early or board-specific control flow: discover firmware or hardware state, select the enabled backend, issue the declared MMIO/firmware calls, and then pass the resulting status upward to generic PowerPC subsystems.

## Dependencies
Direct include dependencies are `linux/swiotlb.h`. Conditional compilation is visibly shaped by `CONFIG_SWIOTLB`. These platform contracts rely on firmware, bridge, or peripheral implementations elsewhere in the architecture tree; this header mostly names the pieces that must remain consistent.

## Integration Points
It integrates with board support, firmware glue, console setup, DMA setup, or platform-management drivers that supply the concrete implementation behind the declarations in this header.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Platform register maps and firmware hooks are vulnerable to stale constants or wrong endianness assumptions, which can wedge hardware or simply leave the platform nonfunctional with very little diagnostic output.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_SWIOTLB`. Signals are mostly platform-specific: early console output, successful interrupt delivery, usable DMA or PCI setup, or successful firmware-management operations on the matching board family. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `swiotlb_detect_4g`.
