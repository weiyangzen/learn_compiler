# Research: sources/linux/drivers/soc/bcm/brcmstb/pm/pm.h

## Purpose
Defines Broadcom STB AON power-management register offsets, bitfields, and assembly entry-point prototypes shared by PM C and assembly code.

## Important APIs/Data Structures
Macros name AON control/status offsets, DDR PHY and timer offsets, timer constants, PM control bits, and S2/S3/S5 configuration masks. MIPS builds declare `brcm_pm_do_s2()`, `brcm_pm_do_s3()`, and `s3_reentry`; non-MIPS declarations cover a separate S2 implementation.

## Control Flow
This header has no runtime flow. It provides constants consumed by `pm-mips.c`, `s2-mips.S`, and `s3-mips.S` to keep C and assembly register programming consistent.

## Dependencies
Depends on `CONFIG_MIPS` and `__ASSEMBLER__` guards so C prototypes are not exposed to assembly preprocessing.

## Integration Points
The assembly files use register offsets and PM masks directly. `pm-mips.c` uses the same values for handshakes, SRAM magic setup, S5 configuration, and mapping decisions.

## Risks
Changing bit definitions can alter low-power hardware sequencing. Prototype mismatches between C and assembly would not be caught by type checking across assembly boundaries.

## Test/Build Signals
Successful BMIPS builds verify symbol/prototype compatibility. Runtime PM tests validate that the shared masks match the hardware AON contract.
