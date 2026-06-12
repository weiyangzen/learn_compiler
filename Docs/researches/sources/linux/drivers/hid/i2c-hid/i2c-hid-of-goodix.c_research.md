# Research: sources/linux/drivers/hid/i2c-hid/i2c-hid-of-goodix.c

## Purpose
This file provides a Device Tree wrapper for Goodix HID-over-I2C touchscreens. It supplies Goodix-specific regulator, reset GPIO, and delay sequencing while relying on the shared I2C HID core for protocol and HID registration.

## Important APIs/Data Structures
- `struct goodix_i2c_hid_timing_data` defines post-power and post-reset delays.
- `struct i2c_hid_of_goodix` stores core ops, `vdd`, `mainboard-vddio`, optional reset GPIO, `goodix,no-reset-during-suspend`, and timing data.
- `goodix_i2c_hid_power_up()` and `goodix_i2c_hid_power_down()` are the core power callbacks.
- The OF match table currently maps `goodix,gt7375p` to `goodix_gt7375p_timing_data`.

## Control Flow
Probe allocates wrapper state, sets power callbacks, gets the reset GPIO initially asserted, acquires `vdd` and `mainboard-vddio`, reads `goodix,no-reset-during-suspend`, loads timing data from the match table, and calls `i2c_hid_core_probe()` with descriptor address `0x0001`.

Power-up optionally asserts reset when reset was skipped during suspend, enables `vdd`, enables `vddio`, waits the post-power delay, deasserts reset, and waits the post-reset delay. Power-down asserts reset unless suspend should avoid reset, then disables `vddio` and `vdd`.

## Dependencies
- Linux I2C, OF, GPIO, regulator, delay, PM, and module APIs.
- `i2c-hid.h` for the core HID-over-I2C interface.
- Device Tree supplies and properties: `vdd`, `mainboard-vddio`, optional `reset`, and `goodix,no-reset-during-suspend`.

## Integration Points
- Registers as `i2c_hid_of_goodix`; remove, shutdown, and PM callbacks are shared core callbacks.
- The Goodix wrapper passes only power sequencing and fixed descriptor address to the common core.
- Core quirks for Goodix product IDs can still apply after descriptor fetch.

## Risks
- If enabling `vddio` fails after `vdd` succeeds, this code returns without disabling `vdd`, so callers rely on later cleanup/power-down paths.
- The `no-reset-during-suspend` property changes reset timing and can affect devices that need a clean reset on every power cycle.
- The fixed descriptor address assumes all matched Goodix devices use `0x0001`.
- Timing data is sparse and must be updated for new compatibles with different reset requirements.

## Test/Build Signals
- Builds as an OF-backed I2C module and exports a single Goodix compatible.
- Probe-time failures expose missing supplies, GPIO errors, or common core probe failures.
- Runtime signals are successful HID descriptor fetch and stable suspend/resume through `i2c_hid_core_pm`.
