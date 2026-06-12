# Research: sources/linux/arch/arm/mach-pxa/smemc.h

## Purpose
Supplies the PXA static-memory-controller register map and bit definitions used by suspend, standby, and external-memory support code.

## Important APIs/Data Structures
- Defines base addresses for PXA2xx and PXA3xx SMEMC blocks and the virtual mapping `SMEMC_VIRT`.
- Exposes named register addresses such as `MDCNFG`, `MDREFR`, `MSC0`-`MSC2`, `MEMCLKCFG`, and `CSADRCFG0`-`CSADRCFG3`.
- Includes helper macros for per-socket PCMCIA timing registers (`MCMEM(s)`, `MCATT(s)`, `MCIO(s)`).
- Provides bit definitions for `MECR`, `MDCNFG`, and `MDREFR`.

## Control Flow
The header has no runtime logic. Control flow appears in consumers that use these constants to save/restore controller state or to execute low-level suspend/standby sequences.

## Dependencies
Depends on the architecture MMIO macro `IOMEM()` and is consumed by assembly and C files in the PXA machine directory.

## Integration Points
Included by `smemc.c`, `sleep.S`, and other PXA low-level PM code. It is the single local source of symbolic register names for SMEMC programming.

## Risks
These constants are hardware-critical. A wrong offset or bit definition would silently corrupt suspend, SDRAM, or PCMCIA timing behavior.

## Test/Build Signals
No standalone test hooks exist. Validation comes from successful compilation of its consumers and correct hardware behavior on PXA systems that touch SMEMC registers.
