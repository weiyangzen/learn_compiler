# Research: sources/linux/drivers/pinctrl/meson/pinctrl-meson8b.c

## Purpose

This file describes pinctrl data for the Amlogic Meson8b SoC family. It provides CBUS and AO-bank pin descriptors, first-generation mux groups, functions, bank register maps, compatible strings, and a built-in driver wrapper around the common Meson core.

## Important APIs/Data Structures

- `meson8b_cbus_pins` and `meson8b_aobus_pins` describe main-domain and always-on pins.
- `meson8b_cbus_groups` and `meson8b_aobus_groups` map GPIO and alternate-function groups to first-generation mux register bits.
- `meson8b_cbus_functions` covers storage, UART, SPI, I2C, Ethernet, HDMI, audio, transport stream, PWM, and clock functions.
- `meson8b_aobus_functions` covers AO UART, I2C, I2S, remote, clock, PWM, SPDIF, and HDMI CEC groups.
- `meson8b_cbus_banks` includes split banks such as `X0..11`, `X16..21`, partial `Y`/`DV` banks, `H`, `CARD`, `BOOT`, and an undocumented `DIF` bank.
- `meson8b_*_pinctrl_data` feed the common probe with pins, groups, functions, banks, and `meson8_pmx_ops`.

## Control Flow

- OF matching on `amlogic,meson8b-cbus-pinctrl` selects CBUS data; `amlogic,meson8b-aobus-pinctrl` selects AO data.
- `meson8b_pinctrl_driver` is registered as a built-in platform driver and uses `meson_pinctrl_probe()`.
- The common core maps the required register ranges, registers the pinctrl device, then registers the GPIO chip.
- Mux selection is handled by `meson8_pmx_ops`, which clears conflicting groups and sets a first-generation mux bit.
- AO-bank data uses `meson8_aobus_parse_dt_extra()` so pull-enable accesses share the pull register map.

## Dependencies

- Shared Meson core from `pinctrl-meson.h`.
- First-generation Meson8 pinmux support from `pinctrl-meson8-pmx.h`.
- Linux pinctrl and platform-driver infrastructure.

## Integration Points

- Board device trees provide CBUS/AO pinctrl nodes with the listed compatible strings and Meson register resources.
- Peripheral pinctrl states use group/function names from the tables.
- gpiolib integration comes from the common core using the bank descriptors in this file.
- The `DIF` bank is exposed in GPIO/pin tables but has unknown GPIO interrupt-controller support according to the in-file comment.

## Risks

- Split and sparse banks increase the risk of off-by-one register descriptors.
- The undocumented `DIF` bank has `-1` IRQ markers and should not be assumed to support interrupts.
- Mux conflicts depend on exhaustive group pin membership; missing a group can leave two functions enabled on one pad.
- AO pull-enable behavior depends on the special parse hook and correct DT resource naming.

## Test/Build Signals

- Build signal: this file must compile with the Meson common core and first-generation pinmux implementation.
- Probe signal: compatible strings bind to built-in driver `meson8b-pinctrl`.
- Runtime signal: pinctrl debugfs should show CBUS/AO groups and functions, and GPIO requests should clear alternate mux groups.
- Board signal: storage, UART, HDMI CEC, Ethernet, and AO functions should select only the intended groups without conflicts.
