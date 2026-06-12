# Research: sources/linux/drivers/pinctrl/spear/pinctrl-spear3xx.c

## Purpose

This file provides the common pinctrl/pinmux data shared by the SPEAr300, SPEAr310, and SPEAr320 drivers. It defines the base SPEAr3xx pin range, common peripheral pin groups, common functions, GPIO-capable common groups, and the exported `spear3xx_machdata` skeleton that variant drivers complete at probe time.

It does not register a platform driver by itself. Instead, variant files include the common header, add SoC-specific groups/functions/modes, mutate `spear3xx_machdata`, and call the shared SPEAr probe.

## Important APIs/Data Structures

- `spear3xx_pins` declares pins 0 through 101 via `SPEAR_PIN_0_TO_101`.
- Common functions/groups include FIRDA, I2C0, SSP chip selects, SSP0, MII0, GPIO0 pin0-pin5, UART0 modem extension, UART0, timer 0/1, and timer 2/3.
- Each common group uses `struct spear_muxreg`, `struct spear_modemux`, and `struct spear_pingroup`; each public function uses `struct spear_function`.
- Several `struct spear_pingroup` and `struct spear_function` objects are non-static exports, matching extern declarations in `pinctrl-spear3xx.h`.
- `DEFINE_MUXREG(...)` creates GPIO mux-register arrays for the common pin groups.
- `spear3xx_gpio_pingroup` lists common GPIO-capable groups with `GPIO_PINGROUP(...)`.
- `spear3xx_machdata` exports common pins and GPIO pingroups. Its variant-specific fields, such as `.groups`, `.functions`, `.pmx_modes`, and mode support, are supplied later by variant drivers.

## Control Flow

There is no runtime entry point in this file. Static objects are linked into the kernel image. SPEAr300, SPEAr310, or SPEAr320 probe code then references the exported objects through `SPEAR3XX_COMMON_PINGROUPS`, `SPEAR3XX_COMMON_FUNCTIONS`, and `spear3xx_machdata`.

When a variant driver probes, it completes `spear3xx_machdata` by installing its own full group/function arrays and by initializing mux register base addresses. At runtime, the generic SPEAr pinctrl core uses the common groups from this file the same way it uses variant-specific groups.

## Dependencies

The file includes `<linux/pinctrl/pinctrl.h>` and `pinctrl-spear3xx.h`. Through that header it depends on common mask definitions, declarations, and the shared SPEAr pinctrl data structures from `pinctrl-spear.h`.

The macros `SPEAR_PIN_0_TO_101`, `DEFINE_MUXREG`, `GPIO_PINGROUP`, and `ARRAY_SIZE` are used but not defined in this file.

## Integration Points

- `pinctrl-spear3xx.h` declares the exported common groups, functions, and `spear3xx_machdata`.
- SPEAr300, SPEAr310, and SPEAr320 drivers include the common groups/functions through `SPEAR3XX_COMMON_PINGROUPS` and `SPEAR3XX_COMMON_FUNCTIONS`.
- Common GPIO metadata is reused by SPEAr310 and SPEAr320 after their probes initialize the register base. SPEAr300 explicitly disables this metadata in its probe.
- The common mux mask values come from the header and map to the SPEAr3xx PMX register bit layout.

## Risks

- `spear3xx_machdata` is exported as a mutable global. The design assumes one SPEAr3xx variant instance; mixed variants would overwrite each other's machine data.
- The common groups use `.reg = -1` before variant-specific base initialization. If a variant forgets to call the init helpers, register writes would be invalid.
- GPIO0 pin group exports are split into six one-pin groups but one `gpio0` function. Consumers must use the exact group names.
- There is a duplicated `.npins = ARRAY_SIZE(gpio0_pin2_pins)` initializer in the `spear3xx_gpio0_pin2_pingroup` definition. It is likely harmless because the same value is repeated, but it is a maintenance smell.
- Common pin groups rely on masks from `pinctrl-spear3xx.h`; any header mismatch affects all SPEAr3xx variants.

## Test/Build Signals

- Compile testing should link this file with each variant driver to verify exported symbols match the header.
- Variant boot tests for SPEAr300/310/320 indirectly test this file because common functions should appear in each registered controller.
- GPIO tests on common groups should verify that variant probes correctly initialize mux register addresses before GPIO requests.
- Pinctrl debugfs should list common groups such as `i2c0_grp`, `ssp0_grp`, `mii0_grp`, `uart0_grp`, and timer groups on all SPEAr3xx variants that include them.
