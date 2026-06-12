# Research: sources/linux/drivers/media/dvb-frontends/helene.c

## Purpose
`helene.c` is the Sony HELENE CXD2858ER tuner driver for terrestrial, cable, satellite, and ISDB systems. It programs tuner analog/digital paths, selects TV-system-specific adjustment parameters, and exposes tuner operations to an existing DVB frontend.

## Important APIs/Data Structures
`struct helene_priv` stores tuned frequency, I2C address/adapter, power state, optional parent tuner-selection callback, and crystal enum. `enum helene_tv_system_t` maps DVB delivery system and bandwidth to Sony internal TV-system IDs. `terr_params[]` provides per-system RF/IF gain, overload, bandwidth, offset, and local polarity settings. Public constructors are `helene_attach()` for terrestrial/cable and `helene_attach_s()` for satellite; an I2C `helene_probe()` installs combined sat/ter ops.

## Control Flow
Common I2C helpers handle burst writes, reads, and masked updates. `helene_x_pon()` performs one-time power-on programming, checks CPU status, calibrates VCO current, disables outputs, and enters standby. `helene_set_params()` dispatches to terrestrial/cable or satellite. Satellite tuning selects RF switch, disables IF output, writes satellite mode and crystal-dependent PLL settings, computes LPF cutoff from delivery system and symbol rate, writes RF frequency in 4 kHz units, enables IQ output, and caches frequency. Terrestrial/cable tuning selects the tuner path, leaves power save, writes analog and AGC settings from `terr_params`, writes RF frequency in kHz, enables IF output, and caches a rounded frequency. Sleep/init transition standby bits.

## Dependencies
The driver depends on Linux I2C, delays, DVB frontend/tuner ops, module registration, and `helene.h`. It assumes the parent frontend gate can expose the tuner bus.

## Integration Points
Legacy callers attach it to a frontend and the driver overwrites `fe->ops.tuner_ops`. The I2C driver path uses `struct helene_config` in platform data, including `fe`, and installs a combined tuner ops table. Parent hardware can use `set_tuner_callback` to switch RF routing.

## Risks
Most internal write helper return values are ignored inside long programming sequences, so partial I2C failures can be hidden. Attach error paths after `helene_x_pon()` do not close the I2C gate before returning. Terrestrial `helene_attach()` installs terrestrial-only ops, while I2C probe installs combined ops; behavior differs by instantiation path. The `xtal_freq_mhz` field in the config is not used by this implementation.

## Test/Build Signals
Build is gated by `CONFIG_DVB_HELENE`; both attach functions are exported GPL and an I2C driver named `helene` is registered. Tests should validate power-on CPU error handling, crystal-dependent setup, delivery-system-to-TV-system mapping, LPF cutoff calculations, gate usage, and both legacy and I2C attach paths.
