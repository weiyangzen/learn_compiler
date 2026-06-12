# Research: sources/linux/drivers/pinctrl/spear/pinctrl-spear320.c

## Purpose

This file is the SPEAr320-specific pinmux driver layer. It is the largest SPEAr3xx variant file in this set and describes a broad mux matrix for automation/networking, expanded, small-printer, and extended hardware modes. It combines common SPEAr3xx groups with many SPEAr320-specific functions and registers the controller for `st,spear320-pinmux`.

The file's purpose is to encode complex register-level routing for display, memory, storage, audio, UARTs, modem signals, RS485, touchscreen, CAN, PWM, SSP, MII, and I2C functions, including several extended-register selections.

## Important APIs/Data Structures

- Register offsets include `PMX_CONFIG_REG` (`0x0C`), `MODE_CONFIG_REG` (`0x10`), and `MODE_EXT_CONFIG_REG` (`0x18`).
- `struct spear_pmx_mode` entries describe `AUTO_NET_SMII_MODE`, `AUTO_NET_MII_MODE`, `AUTO_EXP_MODE`, `SMALL_PRINTERS_MODE`, and `EXTENDED_MODE`.
- Extended mux register macros such as `EXT_CTRL_REG` and `IP_SEL_PAD_*_REG` define alternate pin routing fields beyond the base SPEAr3xx mux register.
- The file defines a large number of pin groups, often as arrays of `struct spear_pingroup`, for alternate placements of the same logical function. Examples include multiple UART3/4/5/6 placements, PWM0/1/2/3 placements, SSP1/2 placements, I2C1/2 placements, and MII variants.
- `spear320_pingroups` aggregates `SPEAR3XX_COMMON_PINGROUPS` plus all SPEAr320-specific group pointers.
- `spear320_functions` aggregates `SPEAR3XX_COMMON_FUNCTIONS` plus SPEAr320 functions such as CLCD, EMI, FSMC, SPP, SDHCI, I2S, UART1-6, RS485, touchscreen, CAN0/1, PWM, SSP, MII, and I2C.
- `spear320_pinctrl_probe` installs these arrays into `spear3xx_machdata`, enables mode support, initializes mux register bases, and delegates to the shared SPEAr probe.

## Control Flow

Static initialization builds the mode descriptors and all mux group/function metadata. At early init, `spear320_pinctrl_init` registers the platform driver. The probe for a matching `st,spear320-pinmux` platform device updates the shared `spear3xx_machdata` with SPEAr320-specific groups and functions.

Probe sets `.modes_supported = true`, attaches `spear320_pmx_modes`, initializes base-relative mux addresses with `pmx_init_addr(&spear3xx_machdata, PMX_CONFIG_REG)`, initializes common GPIO-pingroup register addresses, and calls `spear_pinctrl_probe`.

At runtime, function selection may require both a board mode and one or more mux register writes. Many `spear_modemux` entries are mode-filtered, so the same logical function can have different valid pin placements or register values depending on the selected mode.

## Dependencies

The file includes Linux init/platform headers and `pinctrl-spear3xx.h`. It depends on common SPEAr3xx groups/functions, shared `spear3xx_machdata`, common `PMX_*` masks, and helper functions/macros such as `pmx_init_addr`, `pmx_init_gpio_pingroup_addr`, `spear_pinctrl_probe`, and `ARRAY_SIZE`.

The behavior of these shared helpers is inferred from call sites in the listed files.

## Integration Points

- Device tree binds through `st,spear320-pinmux`.
- Common SPEAr3xx pin groups and functions are reused through the header macros.
- Board pinctrl data must coordinate with the selected SPEAr320 mode because many groups are only valid in specific modes.
- Extended mode uses `MODE_EXT_CONFIG_REG` and extended IP-select registers, so it integrates with hardware fields beyond the base `PMX_CONFIG_REG`.
- GPIO support for common groups is retained and initialized with `pmx_init_gpio_pingroup_addr`.
- The function table exposes many alternative group names for one function, allowing board DTS files to select the physical pin placement.

## Risks

- The mux matrix is highly complex and hand-coded. Incorrect mode masks, alternate-register values, or pin-group array indices can affect unrelated peripherals.
- The same pins are reused across UART, PWM, I2C, touchscreen, CAN, and memory/display functions. Conflicting board pinctrl states are easy to create.
- Array-backed pingroups must remain aligned with their matching group-name arrays and function definitions. Index drift is a realistic maintenance risk.
- The shared `spear3xx_machdata` mutation has the same single-variant assumption as the other SPEAr3xx variant drivers.
- Mode-dependent mux entries can fail silently if a board selects a group that is not valid for the active mode.

## Test/Build Signals

- Build testing should compile the full SPEAr320 table to catch missing array symbols and mismatched group references.
- Boot testing should verify `st,spear320-pinmux` probes and registers both common and SPEAr320-specific groups/functions.
- Runtime tests should cover at least one base-register function, one extended-register function, one mode-dependent alternate placement, and one common GPIO transition.
- Pinctrl debug output should be checked for the large function list, especially UART and PWM alternatives where array indexing mistakes are most likely.
