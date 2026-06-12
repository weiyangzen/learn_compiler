# Research: sources/linux/drivers/pinctrl/pinctrl-eyeq5.c

## Purpose
This file implements the Mobileye EyeQ5-family pinctrl driver for OLB syscon-backed pin banks. It supports the `mobileye,eyeq5-olb` and `mobileye,eyeq6lplus-olb` compatible data sets through an auxiliary device named `clk_eyeq.pinctrl`. The hardware model is intentionally simple: each pin is also a pinctrl group, each group contains exactly one pin, and each pin muxes between GPIO and one pin-specific alternate function.

## Important APIs and Data Structures
The core private state is `struct eq5p_pinctrl`, which owns the `pinctrl_desc`, the MMIO base passed as platform data, and immutable match data. `struct eq5p_match_data` selects the pin descriptor table, function table, bank table, and counts for an SoC variant. `struct eq5p_bank` describes per-bank pin counts and register offsets for pull-down, pull-up, low/high drive-strength, and IO control registers.

Static data tables define the actual hardware surface. `eq5p_eyeq5_pins`, `eq5p_eyeq5_functions`, and `eq5p_eyeq5_banks` cover two banks with PA/PB pins; `eq5p_eyeq6lplus_*` covers one 32-pin PA bank. The function table depends on GPIO being selector 0 via `EQ5P_GPIO_FUNC_SELECTOR`.

The driver registers `eq5p_pinctrl_ops`, `eq5p_pinmux_ops`, and `eq5p_pinconf_ops`. It uses generic pinconf DT parsing via `pinconf_generic_dt_node_to_map_pin` and frees maps with `pinctrl_utils_free_map`.

## Control Flow
Probe is entered through the auxiliary bus. `eq5p_probe()` matches the device OF node against `eq5p_match_table`, allocates `struct eq5p_pinctrl`, takes the register base from `dev_get_platdata()`, fills `pinctrl_desc`, calls `devm_pinctrl_register_and_init()`, and then enables the controller with `pinctrl_enable()`.

Pin and group lookup is direct because selectors equal pin numbers. `eq5p_pinctrl_get_groups_count()` returns the number of pins, `eq5p_pinctrl_get_group_name()` returns the pin name, and `eq5p_pinctrl_get_group_pins()` returns a one-element group.

Mux selection runs through `eq5p_pinmux_set_mux()`. The helper resolves a global pin number into a bank-local offset using `eq5p_pin_to_bank_offset()`, then updates one IOCR bit: cleared for GPIO, set for the alternate function. GPIO requests call the same mux path through `eq5p_pinmux_gpio_request_enable()`.

Pin configuration is handled per pin. `eq5p_pinconf_get()` reads pull-down, pull-up, and two-bit drive strength state. `eq5p_pinconf_set()` supports bias disable, pull-down, pull-up, and drive strength. Drive strength is split across low and high registers by `eq5p_pinconf_set_drive_strength()` after multiplying the pin offset by two.

## Dependencies
The source depends on the Linux pinctrl core, pinmux core, generic pinconf helpers, auxiliary bus registration, OF matching, MMIO accessors, and pinctrl utility helpers. Runtime dependencies are the OLB register window supplied by the parent clock/syscon integration and a compatible OF node matching one of the embedded data sets.

## Integration Points
Device tree pin states integrate through generic pinconf properties and pin names that match the static group names such as `PA0`, `PB12`, or `PA31`. GPIO integration is through `gpio_request_enable`, which forces the selected pin into GPIO mode. Debugfs pin display uses `eq5p_pinctrl_pin_dbg_show()` to report the current function, bias, and drive strength.

The module is bound as an auxiliary driver, not a standalone platform driver. The parent side must create the `clk_eyeq.pinctrl` auxiliary device and provide the OLB base pointer as platform data.

## Risks
The GPIO function must remain selector 0; changing function table order breaks mux polarity. The implementation assumes every non-GPIO function is represented by a group name identical to the pin name, so static data mismatches can make debug output report `unknown` even if muxing still toggles IOCR.

There is no locking around read-modify-write register updates. If another OLB user writes the same registers concurrently, configuration can be lost. The drive-strength setter validates only that the argument fits two bits, not that the encoded values map to board-safe electrical strengths. In `eq5p_pinconf_set()`, the return value of `eq5p_pinconf_set_drive_strength()` is not propagated, although the same pin was already bank-resolved before the call.

## Test and Build Signals
Build coverage should include this driver with auxiliary bus, pinctrl, pinmux, and generic pinconf support enabled. Probe-time success is signaled by successful OF match, registration, and `pinctrl_enable()`. Runtime checks should exercise GPIO muxing, alternate-function muxing, pull-up/down/disable states, and drive-strength values across both low and high drive-strength registers. Debug output should show the expected function, bias, and drive strength for representative PA and PB pins on EyeQ5 and PA pins on EyeQ6LPlus.
