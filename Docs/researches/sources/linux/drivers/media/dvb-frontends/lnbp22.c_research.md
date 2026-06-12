# Research: sources/linux/drivers/media/dvb-frontends/lnbp22.c

## Purpose
This file implements the LNBP22 LNB supply/control IC driver for satellite frontend voltage control.

## Important APIs and Data Structures
`struct lnbp22` stores a four-byte configuration buffer and I2C adapter. Public API is `lnbp22_attach()`. Internal operations are `lnbp22_set_voltage()`, `lnbp22_enable_high_lnb_voltage()`, and `lnbp22_release()`.

## Control Flow
Attach allocates state, initializes a four-byte default configuration, verifies presence by setting voltage off, then installs `release_sec`, `set_voltage`, and `enable_high_lnb_voltage`. Voltage control rewrites byte 3 with power-down defaults plus enable and voltage-select bits for 13 V or 18 V. High-voltage mode toggles the LLC bit and rewrites the whole buffer.

## Dependencies
The file depends on module parameters, I2C transfer, DVB frontend core, and `lnbp22.h`.

## Integration Points
It attaches to a DVB frontend as the SEC voltage provider. The I2C address is fixed at `0x08`; no board-specific address is exposed by the header.

## Risks
Several default bytes are undocumented comments marked with question marks. The driver does not read fault/status bits. It rewrites all four bytes on every operation, so any unknown reserved bits matter. No tone-control op is installed.

## Test and Build Signals
Build signal is `CONFIG_DVB_LNBP22` and exported `lnbp22_attach`. Runtime signals include optional debug logs, attach success, and I2C write success for off/13 V/18 V and LLC changes.
