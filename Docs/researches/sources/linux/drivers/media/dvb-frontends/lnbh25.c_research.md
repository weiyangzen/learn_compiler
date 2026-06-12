# Research: sources/linux/drivers/media/dvb-frontends/lnbh25.c

## Purpose
This file implements the ST LNBH25 satellite LNB supply/control IC driver. It attaches to an existing DVB frontend and overrides SEC voltage control callbacks.

## Important APIs and Data Structures
`struct lnbh25_priv` stores the I2C adapter, 7-bit I2C address, and a three-byte write buffer for DATA1/DATA2 register configuration. Public API is `lnbh25_attach()`. Internal helpers are `lnbh25_set_voltage()`, `lnbh25_read_vmon()`, and `lnbh25_release()`.

## Control Flow
Attach allocates private state, converts the configured address by shifting right, initializes DATA1 to off and DATA2 from config, stores it in `fe->sec_priv`, and verifies the chip by setting voltage off. It then installs `release_sec` and `set_voltage`.

`set_voltage` maps off/13 V/18 V to DATA1 values, writes the three-byte config by I2C, waits for rail settling, and for enabled voltages reads status bytes to detect overload or voltage monitor failure. Release powers off and frees `sec_priv`.

## Dependencies
The file depends on module, slab, delay, I2C transfer, DVB frontend core, and `lnbh25.h`.

## Integration Points
It integrates with any frontend that needs LNB voltage control by replacing `fe->ops.set_voltage`. The caller supplies `struct lnbh25_config`, especially DATA2 feature bits such as tone, low-power, or external tone mode.

## Risks
The address is shifted, so callers must provide the expected 8-bit-style address used by this driver convention. Voltage-on paths intentionally sleep for 120 ms, which affects tune latency. Status failure returns `-EIO`; boards without expected VMON behavior may fail voltage changes.

## Test and Build Signals
Build signal is `CONFIG_DVB_LNBH25` and exported `lnbh25_attach`. Runtime signals include attach log, successful power-off detection, I2C transfer errors, and VMON/overload error logs.
