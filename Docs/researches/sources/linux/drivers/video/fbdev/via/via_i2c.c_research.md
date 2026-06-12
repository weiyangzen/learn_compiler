# Research: sources/linux/drivers/video/fbdev/via/via_i2c.c

## Purpose
`via_i2c.c` implements bit-banged I2C adapters over VIA display ports, plus byte/byte-range convenience accessors used by LCD/DVI/EDID code.

## Important APIs/Data Structures
It uses a static `via_i2c_par[VIAFB_NUM_I2C]` array of `struct via_i2c_stuff` and global `i2c_vdev`. Public functions include `viafb_i2c_readbyte()`, `viafb_i2c_writebyte()`, `viafb_i2c_readbytes()`, `viafb_find_i2c_adapter()`, `viafb_i2c_init()`, and `viafb_i2c_exit()`.

## Control Flow
Probe receives `viafb_dev` platform data, scans port configs, and creates bit-banged adapters for ports whose mode is `VIA_MODE_I2C`. SCL/SDA callbacks manipulate VIA registers under `reg_lock`, with slightly different bit programming for native I2C vs GPIO-backed ports. Read/write helpers validate adapter activity, build I2C messages, and translate short transfers to `-EIO`.

## Dependencies
It depends on Linux platform, I2C bit-bang, delay, module/export, spinlock, and VIA core/i2c headers.

## Integration Points
`via-core.c` creates the `viafb-i2c` platform device and calls init/exit. `viafbdev.c` uses `viafb_find_i2c_adapter()` for aux probing. `lcd.c` and `vt1636.c` use byte helpers for LVDS chips.

## Risks
The adapter array is static and single-device oriented. Target addresses are divided by two in byte helpers, so callers must pass 8-bit-style addresses consistently. Incorrect port mode conflicts with GPIO exposure.

## Test/Build Signals
Build depends on I2C bit algorithm support. Runtime validation should probe EDID and LVDS transmitters on ports 0x26, 0x31, and 0x2C, including inactive-adapter error handling.
