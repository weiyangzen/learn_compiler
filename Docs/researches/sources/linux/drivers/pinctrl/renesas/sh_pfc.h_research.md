# Research: sources/linux/drivers/pinctrl/renesas/sh_pfc.h

## Purpose
This header defines the shared data model and macro language for Renesas SuperH/R-Car SH-PFC pinmux support. SoC-specific pinctrl data files use it to describe pins, groups, functions, config registers, drive/bias tables, GPIO ranges, and pinmux enum relationships consumed by the common SH-PFC core.

## Important APIs/data structures
Core structures include `struct sh_pfc_pin`, `struct sh_pfc_pin_group`, `struct sh_pfc_function`, `struct pinmux_cfg_reg`, `struct pinmux_drive_reg`, `struct pinmux_bias_reg`, `struct pinmux_data_reg`, `struct pinmux_irq`, `struct pinmux_range`, `struct sh_pfc_window`, `struct sh_pfc`, `struct sh_pfc_soc_operations`, and `struct sh_pfc_soc_info`.

Capability flags such as `SH_PFC_PIN_CFG_INPUT`, `SH_PFC_PIN_CFG_OUTPUT`, pull flags, IO-voltage flags, drive-strength support, and `SH_PFC_PIN_CFG_NO_GPIO` describe what each pin can do. Macro families such as `SH_PFC_PIN_GROUP()`, `SH_PFC_FUNCTION()`, `PINMUX_CFG_REG()`, `PINMUX_CFG_REG_VAR()`, `PINMUX_DATA_REG()`, `PINMUX_IPSR_*()`, `PORT_GP_*()`, `PINMUX_GPIO_GP_ALL()`, `PINMUX_DATA_GP_ALL()`, `PINMUX_GPIO()`, `SH_PFC_PIN_CFG()`, and `PORTCR()` generate static table entries with compile-time size checks.

## Control flow
The header itself has no runtime control flow, but it shapes the common driver's flow. SoC files instantiate `sh_pfc_soc_info` with pin arrays, group arrays, function arrays, register tables, pinmux data, and optional operations. The common core later walks those arrays to enumerate groups/functions, configure mux registers, validate pinconf, map GPIOs, and handle bias/power operations.

The macro flow is table-oriented: pins and groups expand from CPU-specific list macros, pinmux data entries associate marks with enum IDs, config register macros validate field widths against enum counts at compile time, and helper macros produce special cases for no-GPIO pins, function GPIOs, R-Car GP pins, and SH-Mobile PORT registers.

## Dependencies
The header depends on Linux `bug.h`, generic pinconf definitions, spinlocks, and stringify support. It assumes including C files define CPU-specific expansion macros such as `CPU_ALL_GP`, `CPU_ALL_PORT`, or `CPU_ALL_NOGP` before using the higher-level generators. It also declares many external `sh_pfc_soc_info` symbols that must be defined by SoC-specific source files selected elsewhere in the Renesas pinctrl build.

## Integration points
`struct sh_pfc_soc_info` is the central contract between SoC pin tables and the common SH-PFC core. `struct sh_pfc_soc_operations` lets SoC code supply initialization, bias get/set, POCCTRL lookup, and PORTCR lookup. The declared bias helper APIs are implemented in `pinctrl.c` and used by SoC operation tables. Kconfig options gate GPIO-specific fields and function GPIO support.

## Risks
The macro system is powerful but brittle: missing CPU list macros, inconsistent enum naming, or mismatched pin/mux array sizes can cause compile failures or wrong generated data. Many relationships are positional, especially register field IDs and group pin/mux arrays. The header declares many SoC info symbols, so build selection must keep declarations and object files aligned. Capability flags must match hardware or the common pinconf/GPIO code will allow unsupported states or reject valid ones.

## Test/build signals
The primary signal is compilation of SoC-specific SH-PFC data using these macros, including compile-time `BUILD_BUG_ON_ZERO` checks in group and register definitions. Runtime signals are indirect: successful SH-PFC pinctrl registration, valid group/function enumeration, mux register writes matching SoC tables, and correct bias/drive/power behavior through the common driver.
