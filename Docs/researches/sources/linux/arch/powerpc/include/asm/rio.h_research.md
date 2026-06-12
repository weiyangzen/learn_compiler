# Research: sources/linux/arch/powerpc/include/asm/rio.h

## Purpose
RapidIO architecture hook that lets PowerPC code delegate machine-check recovery to the Freescale RIO backend when enabled. The header comment frames it as RapidIO architecture support Matt Porter <mporter@kernel.crashing.org>.

## Important APIs/Data Structures
Key callable entry points include `fsl_rio_mcheck_exception`. Important compile-time constants/macros include `ASM_PPC_RIO_H`.

## Control Flow
Platform code uses these declarations as the spine of early or board-specific control flow: discover firmware or hardware state, select the enabled backend, issue the declared MMIO/firmware calls, and then pass the resulting status upward to generic PowerPC subsystems.

## Dependencies
Conditional compilation is visibly shaped by `CONFIG_FSL_RIO`. These platform contracts rely on firmware, bridge, or peripheral implementations elsewhere in the architecture tree; this header mostly names the pieces that must remain consistent.

## Integration Points
It integrates with board support, firmware glue, console setup, DMA setup, or platform-management drivers that supply the concrete implementation behind the declarations in this header.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Platform register maps and firmware hooks are vulnerable to stale constants or wrong endianness assumptions, which can wedge hardware or simply leave the platform nonfunctional with very little diagnostic output.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_FSL_RIO`. Signals are mostly platform-specific: early console output, successful interrupt delivery, usable DMA or PCI setup, or successful firmware-management operations on the matching board family. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `fsl_rio_mcheck_exception`.
