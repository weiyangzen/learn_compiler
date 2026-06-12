# Research: sources/linux/arch/arm/mach-pxa/standby.S

## Purpose
Provides the PXA standby-mode assembly paths for PXA27x and the memory-controller recovery sequence needed by PXA3xx standby.

## Important APIs/Data Structures
- Entry points are `pxa_cpu_standby`, `pm_enter_standby_start`, and `pm_enter_standby_end`.
- For PXA27x it uses `PSSR` and `PWRMODE_STANDBY`.
- For PXA3xx it programs dynamic-memory-controller registers such as `PXA3_MDCNFG`, `PXA3_DDR_HCAL`, `PXA3_DMCIER`, and `PXA3_RCOMP`.

## Control Flow
The PXA27x path clears standby status and issues the standby `mcr` directly. The PXA3xx path is more involved: it preloads the DMC TLB entry, enters standby, then on resume retrains DDR/calibration state and reenables the memory controller before returning to C code.

## Dependencies
Uses ARM linkage/assembler helpers and PXA register definitions from `pxa2xx-regs.h`.

## Integration Points
These entry points are part of the low-level PM/standby sequence selected by PXA platform suspend code. They complement `sleep.S`, which handles deeper sleep states.

## Risks
The resume half runs while normal memory access is still constrained, so register ordering and MMU assumptions are critical. Any change here risks a non-resumable standby path.

## Test/Build Signals
Architecture-specific assembly built only for matching PXA configurations. Validation requires standby entry and recovery on real hardware.
