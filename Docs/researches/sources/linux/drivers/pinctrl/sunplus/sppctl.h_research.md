# Research: sources/linux/drivers/pinctrl/sunplus/sppctl.h

## Purpose

This header defines the shared constants, register layout helpers, data structures, and extern tables for the Sunplus SP7021 pinctrl/GPIO driver. It is the contract between the generic driver logic in `sppctl.c` and the SoC-specific pin/function data compiled into the same `sppinctrl` object.

## Important APIs and Data Structures

- `SPPCTL_MODULE_NAME`: common driver/module label, `"sppctl_sp7021"`.
- `SPPCTL_GPIO_OFF_*`: offsets for the GPIO extension register windows: `FIRST`, `MASTER`, output enable, output, input, input invert, output invert, and open-drain.
- `SPPCTL_FULLY_PINMUX_*`: masks and shift values for fully-pinmux function registers.
- `SPPCTL_MOON_REG_MASK_SHIFT`, `SPPCTL_SET_MOON_REG_BIT()`, and `SPPCTL_CLR_MOON_REG_BIT()`: helpers for MOON-style protected writes where upper bits are write masks and lower bits are controls.
- `FNCE`, `FNCN`, and `EGRP`: table initializer macros for functions with groups, functions without groups, and external groups.
- `enum mux_first_reg`, `enum mux_master_reg`, and `enum pinmux_type`: model FIRST register modes, MASTER register modes, and fully-pinmux versus group-pinmux function classes.
- `struct grp2fp_map`: maps a unified group selector back to function and group indexes.
- `struct sppctl_pdata`: runtime driver state containing mapped register bases, pinctrl descriptors/devices, GPIO range, GPIO chip, and generated group lookup tables.
- `struct sppctl_grp` and `struct sppctl_func`: SoC data-table formats for pin groups and functions.
- Extern declarations for `sppctl_list_funcs`, `sppctl_pmux_list_s`, `sppctl_gpio_list_s`, `sppctl_pins_all`, `sppctl_pins_gpio`, and their size values.

## Control Flow

This file has no executable control flow, but its definitions guide `sppctl.c`. During probe, the driver maps resources into `sppctl_pdata`, builds `unq_grps` and `g2fp_maps` from the extern function and GPIO tables, and uses the enum values to decide whether each pin should be programmed as fully-pinmux, digital GPIO, or IOP.

## Dependencies

The header includes Linux bit operations, GPIO driver types, kernel helpers, pinctrl descriptors, spinlocks, and fixed-width types. The extern declarations depend on the SoC data file linked by the Makefile, while `sppctl.c` depends on all register constants and data structures here.

## Integration Points

The header is the main integration point between generated/static SP7021 pin data and the reusable driver logic. Device-tree binding constants are not defined here, but `sppctl.c` combines those constants with the table formats declared here. The protected-write macros encode hardware behavior shared by MOON and GPIO extension registers.

## Risks

Incorrect register offsets or mask calculations affect every GPIO and mux operation. The function/group table initializer macros rely on correct array lifetimes and `ARRAY_SIZE()` use; passing non-array pointers would produce wrong group counts. The extern size variables must match their arrays, or pinctrl group iteration and GPIO registration can run past valid data or hide valid pins.

## Test and Build Signals

Compile-time signals include successful type checking between `sppctl.c` and the SP7021 data object. Link-time signals confirm all extern arrays and size symbols exist. Runtime signals include correct GPIO count, correct pinctrl group count, and successful register writes using the MOON mask/control format.
