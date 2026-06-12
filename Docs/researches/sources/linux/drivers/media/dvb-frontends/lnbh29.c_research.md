# Research: sources/linux/drivers/media/dvb-frontends/lnbh29.c

## Purpose
This file implements the STMicroelectronics LNBH29 satellite LNB supply/control IC driver for DVB frontend SEC voltage control.

## Important APIs and Data Structures
`struct lnbh29_priv` stores I2C adapter, 7-bit I2C address, and a two-byte register write buffer for DATA register configuration. Public API is `lnbh29_attach()`. Internal helpers are `lnbh29_set_voltage()`, `lnbh29_read_vmon()`, and `lnbh29_release()`.

## Control Flow
Attach allocates private state, shifts the configured address, initializes DATA register from config, stores state in `fe->sec_priv`, and verifies presence by setting voltage off. It then installs `release_sec` and `set_voltage`.

`set_voltage` updates only the VSEL bits for off/13 V/18 V, writes the config, waits for soft-start timing, and reads status for enabled voltages. VMON and overload status bits produce `-EIO`. Release powers off and frees private data.

## Dependencies
The file depends on Linux module/slab/init helpers, I2C transfer, DVB frontend core, and `lnbh29.h`.

## Integration Points
It attaches to an existing satellite frontend and takes ownership of `fe->sec_priv` plus SEC voltage ops. Board config supplies base DATA register bits such as compensation mode.

## Risks
The address is shifted right, matching a legacy 8-bit address convention. The driver checks only overload and voltage-monitor failure, not all defined status bits. Incorrect base DATA config can preserve bad non-VSEL settings across voltage changes.

## Test and Build Signals
Build signal is `CONFIG_DVB_LNBH29` and exported `lnbh29_attach`. Runtime signals include attach info, failed I2C transfer diagnostics, and VMON/overload status errors.
