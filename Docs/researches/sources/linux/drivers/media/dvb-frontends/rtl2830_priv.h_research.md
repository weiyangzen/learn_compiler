# Research: sources/linux/drivers/media/dvb-frontends/rtl2830_priv.h

## Purpose
This private header defines the RTL2830 driver's internal state and small register programming helper type. It centralizes implementation-only includes needed by `rtl2830.c`.

## Important APIs/Data Structures
`struct rtl2830_dev` stores platform data, I2C client, regmap, I2C mux core, embedded `dvb_frontend`, sleep flag, PID filter bitmap, cached frontend status, and cumulative post-bit error/count values used for DVB statistic reporting. `struct rtl2830_reg_val_mask` describes a masked register update with register address, value, and mask.

## Control Flow
There is no executable control flow. The structures are allocated, initialized, and mutated by `rtl2830.c` during probe, init, tuning, status polling, PID filtering, and remove.

## Dependencies
It includes DVB frontend, intlog, the public `rtl2830.h`, I2C mux, math64, regmap, and bitops headers. Those dependencies reflect the implementation's statistic calculations, paged register access, muxed tuner bus, and PID filter bitmap.

## Integration Points
Only `rtl2830.c` should include this file. The embedded frontend and mux pointers connect private driver state to public callbacks stored in `rtl2830_platform_data`.

## Risks
Because `fe.demodulator_priv` stores the I2C client rather than a direct `rtl2830_dev *`, code using this state must consistently call `i2c_get_clientdata()`. The PID filter bitmap is an `unsigned long`; the implementation treats it as 32 bits when writing hardware enable bytes, which is intentional but worth preserving.

## Test/Build Signals
Build validation is successful compilation of `rtl2830.c` with all included kernel APIs. Runtime validation includes correct allocation/freeing of this state, frontend callbacks resolving client data, PID bitmap writes matching filter requests, and cumulative counters updating across status polls.
