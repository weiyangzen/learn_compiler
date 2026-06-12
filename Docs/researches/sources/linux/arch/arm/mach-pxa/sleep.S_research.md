# Research: sources/linux/arch/arm/mach-pxa/sleep.S

## Purpose
Provides the PXA low-level suspend assembly that actually places PXA25x, PXA27x, and PXA3xx CPUs into sleep after higher-level PM code has prepared the platform.

## Important APIs/Data Structures
- Entry points are `pxa3xx_finish_suspend`, `pxa27x_finish_suspend`, and `pxa25x_finish_suspend`.
- Shared tail label `pxa_cpu_do_suspend` performs the final SDRAM self-refresh and `PWRMODE` write.
- Key register constants come from `smemc.h` and `pxa2xx-regs.h`, especially `MDREFR`, `CCCR`, and `PWRMODE`.

## Control Flow
Each configuration-specific entry prepares the correct sleep mode and any required clock workaround state. The common path lowers clocks if needed, forces an external access to drive address lines low, puts SDRAM into self-refresh, writes the CPU power mode register, and then loops until hardware actually sleeps. The code is intentionally linear and cache-friendly because it runs at the point where normal memory access is becoming unsafe.

## Dependencies
Depends on ARM assembler macros plus PXA memory-controller and clock-register definitions. It assumes higher-level PM code has already saved CPU state and selected the desired sleep mode.

## Integration Points
This file is called from the PXA suspend core, not directly from drivers. It is the hardware-facing end of the suspend pipeline that files like `sharpsl_pm.c` eventually reach through `pxa_pm_enter()`.

## Risks
The sequence encodes silicon errata workarounds and specific SDRAM timing assumptions. Reordering accesses, changing clock constants, or invoking the wrong entry point for a CPU family can hang suspend or prevent resume.

## Test/Build Signals
Build coverage is architecture-specific and configuration-gated by PXA CPU family options. Runtime validation is only visible through successful suspend-to-RAM or sleep transitions on the matching hardware.
