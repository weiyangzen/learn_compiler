# Research: sources/linux/drivers/media/dvb-frontends/si21xx.h

## Purpose
`si21xx.h` is the public interface for the SI21xx DVB-S demodulator driver. It lets board drivers describe the demodulator address, attach the frontend when the driver is reachable, and optionally write a raw register through the frontend `.write` callback.

## Important APIs and Data Structures
- `struct si21xx_config` contains `demod_address` and `min_delay_ms`. `demod_address` is consumed by `si21xx.c` for all I2C transfers. `min_delay_ms` is declared for board-level tuning delay configuration, but this source subset does not show it used by the driver implementation.
- `si21xx_attach(const struct si21xx_config *config, struct i2c_adapter *i2c)` is declared when `CONFIG_DVB_SI21XX` is reachable.
- The fallback inline `si21xx_attach()` logs a Kconfig warning and returns `NULL` when the driver is disabled.
- `si21xx_writeregister()` is a small convenience wrapper that sends a two-byte `{ reg, val }` buffer through `fe->ops.write`.

## Control Flow
Consumers include this header, populate `struct si21xx_config`, and call `si21xx_attach()`. With the driver enabled, the external implementation in `si21xx.c` allocates private state and returns a configured `struct dvb_frontend`. With the driver disabled, the inline stub fails early and makes the disabled-driver condition visible in logs.

`si21xx_writeregister()` is synchronous and conditional. It initializes `r` to success, invokes `fe->ops.write` only if present, and returns the callback result. If `.write` is absent, it silently returns `0`.

## Dependencies
The header includes `<linux/dvb/frontend.h>` and `<media/dvb_frontend.h>` for frontend types, enums, and `struct i2c_adapter` visibility through included headers. It depends on Kconfig symbol `CONFIG_DVB_SI21XX` for attach symbol selection.

## Integration Points
The attach declaration is the board-driver boundary. The returned frontend is registered with the DVB core by the caller, and the inline register writer gives board-specific code a minimal escape hatch for demod register pokes after attach.

## Risks
- `min_delay_ms` is not consumed in the paired implementation, so callers expecting tune-delay behavior from this field may be misled.
- `si21xx_writeregister()` returns success when `fe->ops.write` is missing; callers that require the write to happen must validate `.write` themselves or treat a missing callback as an error.
- The disabled-driver stub uses `printk()` from a header inline, which is standard in these DVB headers but can produce runtime warnings if optional board support probes unconditionally.

## Test and Build Signals
Compile coverage should verify both reachable and disabled Kconfig paths. With `CONFIG_DVB_SI21XX=m/y`, callers should resolve the exported `si21xx_attach()` symbol from `si21xx.c`. With it disabled, a board module including this header should still compile and receive `NULL` at attach time. A register-write smoke test should confirm `si21xx_writeregister()` calls the demod `.write` path with exactly two bytes.
