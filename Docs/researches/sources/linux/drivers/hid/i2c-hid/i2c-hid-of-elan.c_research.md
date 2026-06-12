# Research: sources/linux/drivers/hid/i2c-hid/i2c-hid-of-elan.c

## Purpose
This file is a Device Tree I2C driver for Elan and compatible touchscreen controllers that speak HID-over-I2C but need vendor-specific power, reset, and timing sequences before the shared I2C HID core can operate them.

## Important APIs/Data Structures
- `struct elan_i2c_hid_chip_data` captures per-compatible delays, HID descriptor address, optional main supply name, and whether power must follow panel backlight.
- `struct i2c_hid_of_elan` stores the `i2chid_ops`, regulators, reset GPIO, `no-reset-on-power-off` flag, and chip data.
- `elan_i2c_hid_power_up()` and `elan_i2c_hid_power_down()` implement the callbacks passed to the core.
- The OF match table covers `elan,ekth6915`, `elan,ekth6a12nay`, `focaltech,ft8112`, `ilitek,ili9882t`, `ilitek,ili2901`, and `parade,tc3408`.

## Control Flow
Probe allocates wrapper state, installs power callbacks, gets an optional reset GPIO initially asserted, reads `no-reset-on-power-off`, obtains mandatory `vccio` and optional chip-specific main supply, derives `HID_QUIRK_POWER_ON_AFTER_BACKLIGHT` when requested, and calls `i2c_hid_core_probe()` with the chip descriptor address.

Power-up asserts reset, enables the optional main rail, enables IO rail, waits the post-power delay, deasserts reset, and waits the post-reset-on delay. Power-down optionally asserts reset, waits the post-reset-off delay, then disables IO and main rails. Error paths deassert reset when the hardware requests no reset on power-off.

## Dependencies
- Linux I2C, OF matching, GPIO consumer, regulator, delay, HID, PM, and module APIs.
- `i2c-hid.h` for `i2chid_ops`, core probe/remove/shutdown, and PM ops.
- Device Tree properties: reset GPIO, supplies such as `vccio`/`vcc33`, and `no-reset-on-power-off`.

## Integration Points
- Registers as `i2c_hid_of_elan` and delegates all HID protocol behavior to `i2c-hid-core.c`.
- Uses core PM/remove/shutdown callbacks directly in its `i2c_driver`.
- Can trigger core panel-follower behavior through `HID_QUIRK_POWER_ON_AFTER_BACKLIGHT`.
- Compatible data encodes vendor timing requirements instead of reading `hid-descr-addr` from firmware.

## Risks
- Regulator ordering and reset polarity are hardware-sensitive; incorrect compatible data can leave the controller unresponsive.
- `no-reset-on-power-off` intentionally changes reset behavior around shared supplies and can affect power leakage or resume reliability.
- `device_get_match_data()` is assumed to return valid chip data for all bound devices.
- Panel/backlight ordering must match the physical display integration for touchscreens that require it.

## Test/Build Signals
- Builds as an I2C module with OF device table entries and uses `i2c_hid_core_pm`.
- Probe failures identify missing regulators/GPIO errors or core HID probe failures.
- Runtime validation is successful descriptor fetch at address `0x0001` and HID device registration after the declared delays.
