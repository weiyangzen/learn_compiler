# Research: sources/linux/drivers/mtd/lpddr/Kconfig

## Purpose
This Kconfig file defines the selectable LPDDR and LPDDR2 PCM/NVM MTD drivers under an `MTD`-dependent menu.

## Important APIs/Data Structures
The important symbols are `CONFIG_MTD_LPDDR`, `CONFIG_MTD_QINFO_PROBE`, and `CONFIG_MTD_LPDDR2_NVM`. They do not define runtime structures themselves, but they control whether the QINFO probe, LPDDR command-set implementation, and LPDDR2-NVM platform driver are compiled.

## Control Flow
Configuration flow is dependency driven. Selecting `MTD_LPDDR` automatically selects `MTD_QINFO_PROBE`, because LPDDR chips are discovered through the QINFO/PFOW overlay-window interface. `MTD_QINFO_PROBE` also depends on `MTD_LPDDR`, preventing a probe-only build without the LPDDR command set. `MTD_LPDDR2_NVM` is independent of the LPDDR command-set path but depends on `MTD` and `ARM`.

## Dependencies
All options depend on MTD through the surrounding menu. `MTD_LPDDR2_NVM` has an ARM dependency because its implementation uses `writel_relaxed()`. The LPDDR option implicitly depends on the generic MTD map/probe infrastructure used by the source files in the same directory.

## Integration Points
These symbols feed `drivers/mtd/lpddr/Makefile`, mapping options to `qinfo_probe.o`, `lpddr_cmds.o`, and `lpddr2_nvm.o`.

## Risks
The mutual select/dependency relationship between `MTD_LPDDR` and `MTD_QINFO_PROBE` is tight; changes can accidentally make QINFO unavailable or create a configuration cycle. The ARM-only LPDDR2-NVM dependency may hide compile issues on non-ARM architectures.

## Test/Build Signals
Build signals are Kconfig visibility and successful object inclusion. Enabling `MTD_LPDDR` should build both QINFO probe and command code; enabling `MTD_LPDDR2_NVM` should compile only on ARM-capable configurations.
