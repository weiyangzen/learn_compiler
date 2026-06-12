# Research: sources/linux/drivers/pinctrl/realtek/pinctrl-rtd1625.c

## Purpose

This file is the Realtek DHC RTD1625 SoC pin controller description and platform-driver binding. It does not implement the generic pinctrl algorithms itself; instead, it supplies RTD1625-specific pins, groups, functions, mux register fields, pin configuration registers, software configuration fields, register ranges, and OF compatible mappings to the shared Realtek pinctrl core exposed by `pinctrl-rtd.h`.

The SoC is split into four pinctrl banks: `iso`, `isom`, `ve4`, and `main2`. Each bank has its own pin number namespace, descriptor table, register range list, mux table, config table, and `struct rtd_pinctrl_desc`.

## Important APIs and Data Structures

- `enum rtd1625_*_pins_enum` defines symbolic pin indexes for the four banks.
- `static const struct pinctrl_pin_desc rtd1625_*_pins[]` maps those indexes to pinctrl-visible pin names.
- `DECLARE_RTD1625_PIN()` creates one-pin arrays used by groups.
- `RTD1625_GROUP()` builds `struct rtd_pin_group_desc` entries for each named group.
- `RTD1625_FUNC()` builds `struct rtd_pin_func_desc` entries that map a function name to one or more group names.
- `static const struct rtd_pin_desc rtd1625_*_muxes[]` is the main mux metadata. Entries use `RTK_PIN_MUX()` and `RTK_PIN_FUNC()` to describe register offsets, masks, values, and function names.
- `static const struct rtd_pin_config_desc rtd1625_*_configs[]` describes pin electrical configuration fields through `RTK_PIN_CONFIG()`.
- `static const struct rtd_pin_sconfig_desc rtd1625_*_sconfigs[]` describes additional software/config fields through `RTK_PIN_SCONFIG()` for banks that need them.
- `struct rtd_reg_range` and `struct rtd_pin_range` bound the register offsets that each bank may access.
- `struct rtd_pinctrl_desc` aggregates the bank-specific arrays for the shared Realtek core.

## Control Flow

There is no per-pin procedural muxing logic in this file. At module load, `module_platform_driver(rtd1625_pinctrl_driver)` registers a platform driver. Device-tree matching selects one of four `struct rtd_pinctrl_desc` objects via `.data` in `rtd1625_pinctrl_of_match`. `rtd1625_pinctrl_probe()` retrieves that match data with `device_get_match_data()` and forwards the platform device plus descriptor to `rtd_pinctrl_probe()`.

At runtime, all pinctrl operations are driven by the shared Realtek implementation. The core uses the descriptor's pin, group, function, mux, config, sconfig, and register-range arrays to enumerate pinctrl entities, validate register access, and program mux/config fields.

## Dependencies

The file depends on Linux module, OF, platform-device, and pinctrl headers, plus local Realtek definitions from `pinctrl-rtd.h`. It also references `realtek_pinctrl_pm_ops` and `rtd_pinctrl_probe()`, which are provided by the shared Realtek driver code rather than this SoC table file.

The mux and configuration macros must match the structures and semantics expected by `pinctrl-rtd.h`. Register offsets in the RTD1625 tables are relative to the MMIO region supplied by the matched platform device.

## Integration Points

The OF compatible strings are the external integration surface:

- `realtek,rtd1625-iso-pinctrl`
- `realtek,rtd1625-isom-pinctrl`
- `realtek,rtd1625-ve4-pinctrl`
- `realtek,rtd1625-main2-pinctrl`

The driver name is `rtd1625-pinctrl`. Device-tree nodes using these compatibles bind to the same platform driver but receive different descriptor objects. Downstream pinctrl consumers refer to the group and function names defined in this file, such as GPIO, UART, I2C, SD/eMMC, SPI, EJTAG, audio, video, Ethernet, and tristate-related functions.

## Risks

The largest risk is table consistency: every function group name must correspond to a defined group, every mux function string should match a declared function, and every pin index must align across the enum, pin descriptor, group, mux, and config arrays. Because mux values are literal register encodings, wrong masks or shifts can silently route pins to the wrong peripheral.

The four bank descriptors use separate register ranges. A wrong range may either block valid fields in the shared core or allow access outside the intended register area. The `main2` function list contains names such as `aupu0_ejtag_loc1` and `aupu1_ejtag_loc1`; those names should be treated as ABI-like strings once used by device trees, even if they look typo-prone.

## Test and Build Signals

Build coverage requires the Realtek pinctrl core and this object to be selected by the surrounding Kconfig/Makefile outside this file. Useful compile signals are missing macro definitions, mismatched descriptor field names, missing `realtek_pinctrl_pm_ops`, or unresolved `rtd_pinctrl_probe()`.

Runtime smoke signals are successful OF probe for all four compatible strings, pinctrl debugfs enumeration of expected pins/groups/functions, and exercising representative mux/config selections for each bank. Suspend/resume coverage should verify that the shared Realtek PM hooks preserve or restore programmed state.
