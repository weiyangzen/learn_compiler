# Research: sources/linux/drivers/thermal/ti-soc-thermal/Kconfig

## Purpose
This Kconfig file defines configuration symbols for TI SoC thermal support, including the common bandgap driver, optional thermal framework glue, and per-SoC data selections for OMAP3, OMAP4, OMAP5, and DRA752.

## Important APIs/Data Structures
Key symbols are `TI_SOC_THERMAL`, `TI_THERMAL`, `OMAP3_THERMAL`, `OMAP4_THERMAL`, `OMAP5_THERMAL`, and `DRA752_THERMAL`. Dependencies and selections pull in `THERMAL`, `CPU_THERMAL`, `TI_SOC_THERMAL`, `TI_THERMAL`, and SoC architecture predicates.

## Control Flow
Configuration flows from user-visible SoC options to common code. Selecting an SoC option selects `TI_SOC_THERMAL`; most also select `TI_THERMAL` for thermal-zone glue. `TI_SOC_THERMAL` is tristate and depends on SoC support plus OF.

## Dependencies
It depends on architecture symbols such as `ARCH_HAS_BANDGAP`, `ARCH_OMAP3`, `ARCH_OMAP4`, `SOC_OMAP5`, and `SOC_DRA7XX`, plus device tree and thermal framework symbols.

## Integration Points
The symbols control which data objects are visible through `ti-bandgap.h` and which object files are linked by the local Makefile.

## Risks
Incorrect selections can compile common bandgap code without needed data or thermal glue. The options are SoC-gated, so test coverage on one SoC may not cover descriptors for another.

## Test/Build Signals
Build matrix signals are `allyesconfig`/SoC defconfig coverage and module builds with each SoC symbol enabled. Runtime signal is matching OF compatible support from `ti-bandgap.c`.
