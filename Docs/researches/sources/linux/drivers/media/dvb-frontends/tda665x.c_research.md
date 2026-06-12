# Research: sources/linux/drivers/media/dvb-frontends/tda665x.c

## Purpose
`tda665x.c` implements a TDA665x terrestrial/cable PLL tuner driver. It attaches tuner ops to an existing DVB frontend, computes divider and band-control bytes from requested frequency, writes them over I2C, and reports cached frequency and PLL lock status.

## Important APIs and Data Structures
`struct tda665x_state` stores the parent frontend, I2C adapter, immutable `tda665x_config`, cached frequency, and bandwidth. The exported API is `tda665x_attach(fe, config, i2c)`. `tda665x_ops` implements `.set_params`, `.get_frequency`, `.get_status`, and `.release`.

## Control Flow
Attach allocates state, installs `fe->tuner_priv`, copies tuner ops, and fills tuner info from config. `set_params()` calls `tda665x_set_frequency()` with `dtv_property_cache.frequency`. Frequency setting validates against config limits, applies offset and reference scaling, builds PLL bytes and band/current-control bits for VHF-L, VHF-H, or UHF, writes the buffer over I2C, waits 20 ms, reads lock status, and caches the frequency if locked.

## Dependencies
The driver depends on DVB frontend APIs, I2C transfers, slab allocation, and `tda665x.h` for board config. It does not use a demodulator I2C gate directly, so the caller must ensure the adapter path is accessible.

## Integration Points
Board drivers pair this tuner with a demodulator frontend by calling `tda665x_attach()`. DVB core then reaches it through `fe->ops.tuner_ops.set_params` during frontend tuning.

## Risks
The frequency limit check appears inverted relative to normal min/max naming: it rejects when `new_frequency < frequency_max` or `new_frequency > frequency_min`, which is suspicious unless board configs use reversed values. `tda665x_write()` accepts a length but `tda665x_set_frequency()` passes 5 bytes while `buf` is declared as 4 bytes, a clear overrun risk in this source. Lock failure logs an error but still returns 0 after the write path.

## Test and Build Signals
Build signal is `CONFIG_DVB_TDA665x`. Runtime validation should include attach info, successful I2C write/read, PLL lock status, and frequency cache updates. Static analysis or compiler diagnostics should be watched closely for the buffer length and limit-check issues.
