# Research: sources/linux/drivers/pinctrl/nomadik/pinctrl-nomadik-stn8815.c

## Purpose
This file supplies the STN8815-specific pin, mux-group, and function tables for the shared Nomadik pinctrl core. It describes which package pins exist, how peripheral groups map onto those pins, and which mux functions expose each group.

Unlike DB8500, this table does not define PRCM alternate-Cx metadata. It is a compact SoC description with normal Nomadik alternate settings only.

## Important APIs and Data Structures
- `STN8815_PIN_*` constants: symbolic names for GPIO-numbered package pins, using `_GPIO(offset)` identity mapping.
- `nmk_stn8815_pins`: array of 124 `struct pinctrl_pin_desc` entries using names like `GPIO0_B4`. The comments note that GPIOs 124-127 are not routed to pins.
- Per-function group pin arrays: examples include `u0txrx_a_1_pins`, `mmcsd_a_1_pins`, `u1_b_1_pins`, `clcd_16_23_b_1_pins`, `usbfs_b_1_pins`, and `usbhs_c_1_pins`.
- `nmk_stn8815_groups`: 13 `struct nmk_pingroup` entries associating named groups with `NMK_GPIO_ALT_A`, `NMK_GPIO_ALT_B`, or `NMK_GPIO_ALT_C`.
- `STN8815_FUNC_GROUPS()` and `FUNCTION()`: local helper macros for constructing function-to-group tables.
- `nmk_stn8815_functions`: 8 functions: `u0`, `mmcsd`, `u1`, `i2c1`, `i2c0`, `i2cusb`, `clcd`, and `usb`.
- `nmk_stn8815_soc`: the `struct nmk_pinctrl_soc_data` consumed by the shared Nomadik driver.
- `nmk_pinctrl_stn8815_init()`: exports the STN8815 SoC table through an output pointer.

## Control Flow
The file is passive table data until `pinctrl-nomadik.c` probes a device whose match data is `PINCTRL_NMK_STN8815`. The core calls `nmk_pinctrl_stn8815_init()`, stores the returned `nmk_stn8815_soc`, and exposes its pins, groups, and functions through pinctrl callbacks.

Device-tree mux requests name a function and one or more groups. The core resolves those names against `nmk_stn8815_functions` and `nmk_stn8815_groups`, then programs the GPIO bank alternate-function bits for each pin in the selected group.

## Dependencies
- Uses Linux pinctrl descriptors from `<linux/pinctrl/pinctrl.h>`.
- Depends on `linux/gpio/gpio-nomadik.h` for Nomadik SoC-data structures and `NMK_PIN_GROUP()`.
- Requires the shared Nomadik core to register the platform driver, parse device-tree pinctrl maps, and program the actual GPIO alternate-function registers.

## Integration Points
- Selected by the core for compatible `stericsson,stn8815-pinctrl`.
- Function names and group names are part of the device-tree ABI for STN8815 pinmux consumers.
- Pin names provide debug and pinctrl-visible names that correspond to GPIO number and package ball, matching board schematic conventions.

## Risks
- This file encodes hardware truth in string and array tables. A group string typo or wrong pin constant can cause runtime pinctrl map failures or silent misrouting.
- GPIOs 124-127 are explicitly not routed. Adding descriptors for them or assuming a 128-pin routed range would be incorrect.
- USB full-speed and high-speed groups overlap on several pins with different alternate settings. Consumers must select the correct group for the intended controller.
- There is no local PRCM fallback path in this SoC table; any future STN8815 variant needing extended alternate-C selection would require new metadata and core support.

## Test and Build Signals
- Compile signal is successful build of the Nomadik pinctrl driver with this table included.
- Runtime probe signal is `stericsson,stn8815-pinctrl` binding successfully and exposing 124 named pins, 13 groups, and 8 functions.
- Pinctrl state tests should cover at least an alt A group, an alt B group, and the `usbhs_c_1` alt C group to exercise the core's alternate-function programming paths.
- Device-tree validation should confirm that all function `groups` strings refer to names present in `nmk_stn8815_groups`.
