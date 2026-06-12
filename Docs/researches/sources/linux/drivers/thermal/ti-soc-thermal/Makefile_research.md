# Research: sources/linux/drivers/thermal/ti-soc-thermal/Makefile

## Purpose
This Makefile composes the TI SoC thermal module from the common bandgap driver, optional thermal glue, and SoC-specific descriptor files.

## Important APIs/Data Structures
The main object is `ti-soc-thermal.o`. Component object lists are controlled by `CONFIG_TI_SOC_THERMAL`, `CONFIG_TI_THERMAL`, `CONFIG_OMAP3_THERMAL`, `CONFIG_OMAP4_THERMAL`, `CONFIG_OMAP5_THERMAL`, and `CONFIG_DRA752_THERMAL`.

## Control Flow
Kbuild always adds `ti-bandgap.o` to `ti-soc-thermal-y`. Optional config symbols append `ti-thermal-common.o` and the relevant `*-thermal-data.o` files. The final module is linked when `CONFIG_TI_SOC_THERMAL` is enabled.

## Dependencies
It depends on Kconfig symbols from the same directory and the kernel Kbuild object aggregation rules.

## Integration Points
The linked data files provide the `ti_bandgap_data` instances referenced by OF match entries in `ti-bandgap.c`.

## Risks
Adding a new SoC requires both Kconfig and Makefile updates. Missing the data object would leave an external declaration unresolved or a compatible without descriptor data.

## Test/Build Signals
Build signals are successful link of `ti-soc-thermal.o` under all selected SoC combinations and absence of unresolved `*_data` symbols.
