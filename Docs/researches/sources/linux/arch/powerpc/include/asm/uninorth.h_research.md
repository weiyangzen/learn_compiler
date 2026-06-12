# Research: sources/linux/arch/powerpc/include/asm/uninorth.h

## Purpose
Large register and bitfield map for Apple's UniNorth/U2/U3 host bridge, AGP, clocks, and power-management controls. The header comment frames it as uninorth.h: definitions for using the "UniNorth" host bridge chip from Apple. This chip is used on "Core99" machines This also includes U2 used on more recent MacRISC2/3.

## Important APIs/Data Structures
Important compile-time constants/macros include `__ASM_UNINORTH_H__`, `UNI_N_ADDR_SELECT`, `UNI_N_ADDR_COARSE_MASK`, `UNI_N_ADDR_FINE_MASK`, `UNI_N_CFG_GART_BASE`, `UNI_N_CFG_AGP_BASE`, `UNI_N_CFG_GART_CTRL`, `UNI_N_CFG_INTERNAL_STATUS`.

## Control Flow
Platform code uses these declarations as the spine of early or board-specific control flow: discover firmware or hardware state, select the enabled backend, issue the declared MMIO/firmware calls, and then pass the resulting status upward to generic PowerPC subsystems.

## Dependencies
These platform contracts rely on firmware, bridge, or peripheral implementations elsewhere in the architecture tree; this header mostly names the pieces that must remain consistent.

## Integration Points
It integrates with board support, firmware glue, console setup, DMA setup, or platform-management drivers that supply the concrete implementation behind the declarations in this header.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Platform register maps and firmware hooks are vulnerable to stale constants or wrong endianness assumptions, which can wedge hardware or simply leave the platform nonfunctional with very little diagnostic output.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. Signals are mostly platform-specific: early console output, successful interrupt delivery, usable DMA or PCI setup, or successful firmware-management operations on the matching board family. Because the file is macro-heavy, breakage often appears first as compile-time constant mismatches or preprocessor-driven build failures rather than linker errors.
