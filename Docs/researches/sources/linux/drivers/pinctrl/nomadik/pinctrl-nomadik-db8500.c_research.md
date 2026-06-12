# Research: sources/linux/drivers/pinctrl/nomadik/pinctrl-nomadik-db8500.c

## Purpose
This file is the DB8500 SoC data provider for the Nomadik pinctrl core. It enumerates the DB8500 package pins, names them by GPIO number and ball position, defines all supported mux groups and functions, and supplies DB8500-specific PRCM GPIOCR metadata for extended alternate-C selections.

It does not program hardware directly. Its role is to populate a `struct nmk_pinctrl_soc_data` instance consumed by `pinctrl-nomadik.c` when the device tree match data selects `PINCTRL_NMK_DB8500`.

## Important APIs and Data Structures
- `nmk_db8500_pins`: array of 166 `struct pinctrl_pin_desc` entries created with `PINCTRL_PIN()`. Pin numbers are sparse in places, with comments marking holes in the GPIO numbering.
- `DB8500_PIN_*` constants: symbolic ball-name aliases for GPIO offsets. These are used by pin group arrays rather than embedding raw numbers.
- Per-group pin arrays such as `u0_a_1_pins`, `mc0_a_1_pins`, `u2rxtx_c_1_pins`, and `spi2_oc1_1_pins`: static unsigned arrays describing physical pins used by each mux group.
- `nmk_db8500_groups`: array of 146 `struct nmk_pingroup` entries built with `NMK_PIN_GROUP()`. Each entry binds a group name and pin list to a Nomadik alternate setting such as `NMK_GPIO_ALT_A`, `NMK_GPIO_ALT_B`, `NMK_GPIO_ALT_C`, or extended `NMK_GPIO_ALT_C*` variants.
- `DB8500_FUNC_GROUPS()` and `FUNCTION()`: local table-construction macros that map function names to supported group names.
- `nmk_db8500_functions`: array of 51 `struct nmk_function` entries covering UART, MSP, MMC, LCD, keypad, I2C, SPI, USB, STM, modem, trace, and other DB8500 functions.
- `db8500_altcx_pins`: PRCM GPIOCR alternate-Cx descriptors. These identify pins requiring PRCM bit selection beyond the normal GPIO AFSLA/AFSLB alternate-C encoding.
- `db8500_prcm_gpiocr_regs`: register-offset lookup for PRCM GPIOCR1 and GPIOCR2.
- `nmk_db8500_soc`: exported SoC-data object tying pins, groups, functions, alternate-Cx descriptors, and PRCM register offsets together.
- `nmk_pinctrl_db8500_init()`: the only callable function in this file; it returns `&nmk_db8500_soc` through an output pointer.

## Control Flow
At runtime, `pinctrl-nomadik.c` selects this file through `nmk_pinctrl_db8500_init()` when the matched compatible is `stericsson,db8500-pinctrl`. The core then registers the generic Nomadik pinctrl descriptor using `nmk_db8500_soc.pins` and consults `nmk_db8500_soc.groups` and `nmk_db8500_soc.functions` for pinctrl group and function callbacks.

When a mux group is selected, the core uses the group pin numbers and `altsetting` from `nmk_db8500_groups` to program GPIO alternate-function bits. If the selected group uses alternate-C or an extended alternate-Cx value, the core can also consult `db8500_altcx_pins` and `db8500_prcm_gpiocr_regs` to set or clear PRCM GPIOCR bits.

## Dependencies
- Requires the Nomadik pinctrl core declarations from `linux/gpio/gpio-nomadik.h`, including `struct nmk_pinctrl_soc_data`, `struct nmk_pingroup`, `struct nmk_function`, `NMK_PIN_GROUP()`, and PRCM GPIOCR descriptor macros.
- Uses Linux pinctrl descriptors from `<linux/pinctrl/pinctrl.h>`.
- Depends on the generic Nomadik core file to interpret the tables; this file itself has no platform driver or module init.

## Integration Points
- Device tree compatible `stericsson,db8500-pinctrl` is handled by the Nomadik core and leads to this table being installed.
- Group names in this file are the names consumers use in Nomadik pinctrl device-tree `groups` properties.
- Function names in `nmk_db8500_functions` are the names consumers use in device-tree `function` properties.
- PRCM data integrates with the core's alternate-Cx handling and with a `prcm` phandle supplied to the pinctrl node.

## Risks
- The file is mostly static hardware description, so correctness depends on table fidelity: a wrong pin number, group membership, or alternate setting will route a peripheral to the wrong pad.
- DB8500 pin numbering is sparse. Code that assumes dense pins would be wrong, but this file correctly preserves holes through explicit pin numbers.
- Alternate-Cx groups depend on PRCM metadata. Missing or incorrect `db8500_altcx_pins` entries can leave a group apparently selected in GPIO registers while the PRCM selector still points elsewhere.
- Function-to-group strings must exactly match `nmk_db8500_groups` names. There is no local compile-time validation that every string names a real group.
- Some comments show uncertainty around particular mappings; these are hardware-table risks rather than algorithmic risks.

## Test and Build Signals
- Build coverage comes from compiling the Nomadik pinctrl driver with DB8500 support enabled by the surrounding kernel configuration.
- Useful static checks include verifying that `ARRAY_SIZE(nmk_db8500_pins)`, group counts, and function counts match expectations and that all function group strings resolve to entries in `nmk_db8500_groups`.
- Runtime signals are successful probing of `stericsson,db8500-pinctrl`, absence of missing PRCM-base errors, and successful pinctrl state selection by consumers using DB8500 group and function names.
- Hardware validation should exercise representative groups from alt A, alt B, normal alt C, and extended alt-Cx categories, because they use different programming paths in the core.
