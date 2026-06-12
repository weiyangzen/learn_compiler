# Research: sources/linux/arch/powerpc/include/asm/uic.h

## Purpose
IBM PPC4xx UIC initialization and IRQ fetch interface. The header comment frames it as IBM PPC4xx UIC external definitions and structure.

## Important APIs/Data Structures
Key callable entry points include `uic_init_tree`, `uic_get_irq`. Important compile-time constants/macros include `_ASM_POWERPC_UIC_H`.

## Control Flow
Platform code uses these declarations as the spine of early or board-specific control flow: discover firmware or hardware state, select the enabled backend, issue the declared MMIO/firmware calls, and then pass the resulting status upward to generic PowerPC subsystems.

## Dependencies
These platform contracts rely on firmware, bridge, or peripheral implementations elsewhere in the architecture tree; this header mostly names the pieces that must remain consistent.

## Integration Points
It integrates with board support, firmware glue, console setup, DMA setup, or platform-management drivers that supply the concrete implementation behind the declarations in this header.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Platform register maps and firmware hooks are vulnerable to stale constants or wrong endianness assumptions, which can wedge hardware or simply leave the platform nonfunctional with very little diagnostic output.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. Signals are mostly platform-specific: early console output, successful interrupt delivery, usable DMA or PCI setup, or successful firmware-management operations on the matching board family. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `uic_init_tree`, `uic_get_irq`.
