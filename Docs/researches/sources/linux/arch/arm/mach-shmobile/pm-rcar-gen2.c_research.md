# Research: sources/linux/arch/arm/mach-shmobile/pm-rcar-gen2.c

## Purpose
This file prepares R-Car Gen2 and related RZ/G1 systems for secondary CPU boot and suspend-resume by installing reset vectors in SRAM and programming the reset controller boot-address registers. It is effectively the board-family PM/bootstrap glue for APMU-managed multicore systems.

## Important APIs/Data Structures
Its main API is `rcar_gen2_pm_init()`, declared in `rcar-gen2.h`. Important constants include the RST register block offsets, the CA15/CA7 boot-address and reset-control registers, `SBAR_BAREN`, the reset magic values, and the fallback SRAM location `ICRAM1`.

## Control Flow
Initialization first reserves low boot-area memory, scans DT CPU nodes to determine whether A7 and/or A15 clusters exist, locates a `renesas,smp-sram` region or falls back to hard-coded ICRAM, validates size and 256 KiB alignment, copies either the generic or Gen2 boot vector into SRAM, then programs CA15 and/or CA7 BAR/RESET registers to point at that stub and deassert cluster reset. It finishes by calling `shmobile_smp_apmu_suspend_init()` so suspend uses the APMU-aware path.

## Dependencies
It depends on the shared boot-vector symbols from `headsmp.S`, DT CPU and SRAM descriptions, low-level I/O helpers, and the reset-controller layout for Gen2 hardware. It is normally invoked from `platsmp-apmu.c`.

## Integration Points
This file is the bridge between the APMU SMP backend and the shared assembly boot vectors. Without it, `headsmp-apmu.S` and `headsmp.S` would exist but no reset controller would point released CPUs at the installed SRAM stub.

## Risks
The alignment and memory-size checks are strict because BAR registers require coarse alignment; getting this wrong makes secondary boot fail completely. The file also couples closely to bootloader and reset-controller expectations, so DT changes or SoC variations can easily break it.

## Test/Build Signals
Build success requires the shared boot-vector symbols and DT helpers to resolve. Runtime signals include successful release of CA7/CA15 secondaries and correct suspend/resume behavior on Gen2 systems using the installed vectors.
