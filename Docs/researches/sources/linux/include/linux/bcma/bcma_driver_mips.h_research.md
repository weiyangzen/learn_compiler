# Research: sources/linux/include/linux/bcma/bcma_driver_mips.h

## Purpose
This header defines BCMA MIPS core register constants and driver state used for Broadcom SoC CPU, IRQ, and flash-window setup.

## Important APIs/Data Structures
It declares MIPS interrupt routing masks for `BCMA_MIPS_IPSFLAG`, MIPS 74K register offsets, OOB select offsets, and `struct bcma_drv_mips`, which stores the associated core plus setup and early-setup flags. The only function declaration is `bcma_cpu_clock()`.

## Control Flow
During BCMA bus setup on MIPS SoCs, the MIPS core is discovered and initialized, IRQ routing can be interpreted through the IPSFLAG masks, and consumers can query the CPU clock.

## Dependencies
It depends on BCMA core types and SoC/MIPS configuration. Some serial-port details are coordinated with ChipCommon under `CONFIG_BCMA_DRIVER_MIPS`.

## Integration Points
MIPS platform boot, interrupt routing, ChipCommon serial discovery, flash mapping, and BCMA SoC device registration integrate here.

## Risks
Risks include incorrect IRQ routing mask/shift usage, revision-specific register misuse, and assuming the MIPS 74K offsets apply to unrelated cores.

## Test/Build Signals
Signals include successful MIPS BCMA boot, expected IRQ mapping, and plausible `bcma_cpu_clock()` results for supported SoCs.
