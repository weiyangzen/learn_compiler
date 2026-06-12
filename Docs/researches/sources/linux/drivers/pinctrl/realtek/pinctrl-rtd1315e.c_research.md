# Research: sources/linux/drivers/pinctrl/realtek/pinctrl-rtd1315e.c

## Purpose

This file is the Realtek DHC RTD1315E ISO-domain pin controller driver. It describes the RTD1315E pin namespace, one-pin pinctrl groups, mux functions, register fields, electrical pin configuration fields, and the platform-driver binding that hands those tables to the shared Realtek pinctrl core.

The implementation is almost entirely declarative. It does not implement mux or config algorithms locally; instead it builds `struct rtd_pinctrl_desc rtd1315e_iso_pinctrl_desc` and passes it to `rtd_pinctrl_probe()`.

## Important APIs/Data Structures

- `enum rtd13xxe_iso_pins` assigns stable numeric IDs for ISO pins and control pseudo-pins. The list covers GPIOs, eMMC signals, USB CC pins, HIF pins, UART0, IR, location selectors such as `ur2_loc`/`gspi_loc`, debug controls, boot/reset/test pins, and several dummy holes.
- `rtd1315e_iso_pins[]` maps each enum value to a Linux `pinctrl_pin_desc` name via `PINCTRL_PIN()`.
- `DECLARE_RTD1315E_PIN()` creates single-pin arrays such as `rtd1315e_gpio_12_pins[]`; `RTD1315E_GROUP()` turns those arrays into `struct rtd_pin_group_desc` entries.
- `rtd1315e_pin_groups[]` is the SoC's group catalog. Most groups are single physical pins, and selector pseudo-pins are modeled as groups so function choices can include both a signal pin and its location-control bit.
- `rtd1315e_*_groups[]` arrays define function-to-group memberships. Major functions include `gpio`, `nf`, `emmc`, `ao`, GSPI/UART/I2C/PWM/SD/audio/VTC/HIF/EJTAG/debug functions, and explicit disable/enable functions for location selectors.
- `rtd1315e_pin_functions[]` exposes those function names and group lists as `struct rtd_pin_func_desc` entries.
- `rtd1315e_iso_muxes[]` indexes mux descriptors by pin enum using `RTK_PIN_MUX()` and `RTK_PIN_FUNC()`. Each descriptor records the register offset, bit mask, and encoded function values for that pin.
- `rtd1315e_iso_configs[]` and `rtd1315e_iso_sconfigs[]` provide electrical configuration metadata through `RTK_PIN_CONFIG()` and `RTK_PIN_SCONFIG()`. The config table is sized to `ARRAY_SIZE(rtd1315e_iso_pins)`, preserving enum-indexed access even when not every pin has config data.
- `rtd1315e_iso_pinctrl_desc` aggregates pins, groups, functions, muxes, configs, and special configs for the common driver.

## Control Flow

At kernel init time, `arch_initcall(rtd1315e_pinctrl_init)` registers `rtd1315e_pinctrl_driver`. Device-tree matching uses the compatible string `realtek,rtd1315e-pinctrl`. When a matching platform device probes, `rtd1315e_pinctrl_probe()` calls `rtd_pinctrl_probe(pdev, &rtd1315e_iso_pinctrl_desc)`.

After that handoff, all operational behavior is table-driven by the shared Realtek pinctrl code. Function selection resolves a function name from `rtd1315e_pin_functions[]`, resolves affected groups from the corresponding group-name arrays, then uses `rtd1315e_iso_muxes[]` entries to write the register field values declared with `RTK_PIN_FUNC()`. Pin configuration requests use `rtd1315e_iso_configs[]` and `rtd1315e_iso_sconfigs[]`.

Module exit unregisters the platform driver through `rtd1315e_pinctrl_exit()`.

## Dependencies

This file depends on standard Linux platform, OF, module, and pinctrl headers: `linux/module.h`, `linux/of.h`, `linux/platform_device.h`, and `linux/pinctrl/pinctrl.h`.

It also depends on the local Realtek pinctrl contract from `pinctrl-rtd.h`. From this file's call sites, that contract supplies `struct rtd_pin_group_desc`, `struct rtd_pin_func_desc`, `struct rtd_pin_desc`, `struct rtd_pin_config_desc`, `struct rtd_pin_sconfig_desc`, `struct rtd_pinctrl_desc`, `rtd_pinctrl_probe()`, and helper macros such as `RTK_PIN_MUX`, `RTK_PIN_FUNC`, `RTK_PIN_CONFIG`, `RTK_PIN_SCONFIG`, `SHIFT_LEFT`, `NA`, and `PADDRI_4_8`.

## Integration Points

- Device tree selects this driver with `compatible = "realtek,rtd1315e-pinctrl"`.
- The Linux platform bus owns bind/unbind through `rtd1315e_pinctrl_driver`.
- The Linux pinctrl subsystem consumes the names in `rtd1315e_pin_functions[]` and `rtd1315e_pin_groups[]`; board DTS pinctrl states must use these exact strings.
- The shared Realtek pinctrl core consumes the table aggregate in `rtd1315e_iso_pinctrl_desc`.
- Peripheral drivers integrate indirectly by requesting pinctrl states for UART, I2C, PWM, SD/eMMC, SPI/NF, HIF, USB CC, audio, debug, and EJTAG functions.

## Risks

- The enum order is a hardware ABI inside this table set. Any mismatch between `enum rtd13xxe_iso_pins`, `rtd1315e_iso_pins[]`, mux indexes, and config indexes can silently program the wrong register field.
- Several selector controls are represented as pseudo-pin groups (`ur2_loc`, `gspi_loc`, `spdif_loc`, `hif_en_loc`, audio/EJTAG location pins). Missing those groups from a function can leave the signal pins muxed without selecting the intended location.
- Dummy pins appear in the enum and pin list but are intentionally omitted from many function/group arrays. Expanding GPIO coverage must distinguish real GPIOs from reserved holes.
- Encoded mux values use overlapping hardware choices such as `0xf` for `iso_tristate` or debug output on many pins. A wrong function string or bit shift can route a pin into high-impedance/debug mode.
- RTD1315E differs from nearby RTD1319D and RTD1619B layouts. Copying register offsets or group memberships across variants is risky because the eMMC/GPIO arrangement and available peripheral functions differ.
- `__maybe_unused` single-pin arrays suppress warnings for future-use pins. This can hide stale declarations if a group is declared but never made reachable by a function.

## Test/Build Signals

- Build coverage should compile this file as part of the Realtek pinctrl driver set and catch undefined group arrays, function arrays, macros, enum names, or struct fields.
- A useful static check is that every string in each `rtd1315e_*_groups[]` function list exists in `rtd1315e_pin_groups[]`.
- Another useful check is that each function name referenced in `RTK_PIN_FUNC(..., "name")` exists in `rtd1315e_pin_functions[]`.
- Runtime probe success requires a platform device with `realtek,rtd1315e-pinctrl`; successful probe implies `rtd_pinctrl_probe()` accepted the descriptor and registered pinctrl data.
- Hardware validation should exercise representative muxes from each register range: eMMC/NF, UART0/UART1/UART2 locations, GSPI locations, I2C, PWM, SD/HIF, USB CC, audio/VTC, and debug/disable selectors.
