# Research: sources/linux/drivers/media/dvb-frontends/lnbp21.c

## Purpose
This file implements the LNBP21 LNB supply/control IC and also provides the shared implementation for LNBH24.

## Important APIs and Data Structures
`struct lnbp21` stores the current one-byte system register, forced-set mask, forced-clear mask, I2C adapter, and I2C address. Public APIs are `lnbp21_attach()` and `lnbh24_attach()`. Internal operations include `lnbp21_set_voltage()`, `lnbp21_enable_high_lnb_voltage()`, `lnbp21_set_tone()`, `lnbp21_release()`, and shared `lnbx2x_attach()`.

## Control Flow
The shared attach helper allocates state, records default config/address/override masks, verifies the chip by setting voltage off, and installs SEC callbacks. Voltage changes clear enable and voltage-select bits, apply off/13 V/18 V mapping, force override bits, and write the one-byte register. High-voltage mode toggles line length compensation. Tone control toggles TEN unless disabled by override-clear for LNBH24.

`lnbp21_attach()` uses fixed address `0x08` and default `LNBP21_ISEL`. `lnbh24_attach()` accepts an address and uses default `LNBH24_TTX`.

## Dependencies
The file depends on DVB frontend core, Linux I2C, kernel allocation, and both `lnbp21.h` and `lnbh24.h`.

## Integration Points
It attaches to existing satellite frontends through `fe->sec_priv` and overrides `release_sec`, `set_voltage`, `enable_high_lnb_voltage`, and sometimes `set_tone`.

## Risks
The implementation uses simple one-byte writes and does not read back fault bits. Override masks can force conflicting states. Attach failure frees state but does not explicitly clear `fe->sec_priv` on the shared failure path. LNBH24 tone behavior depends on LNBH24 bit definitions in the shared LNBP21 driver.

## Test and Build Signals
Build signal is `CONFIG_DVB_LNBP21`, with exported symbols for both LNBP21 and LNBH24 attach. Runtime signals include `"LNBx2x attached"` logs and successful I2C writes during voltage/tone operations.
