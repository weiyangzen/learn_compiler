# Research: sources/linux/drivers/media/dvb-frontends/zd1301_demod.h

## Purpose
Defines the platform-data contract and exported accessors for the ZD1301 demodulator platform driver.

## Important APIs/Data Structures
- `struct zd1301_demod_platform_data` contains an opaque `reg_priv` and callback functions `reg_read(void *, u16, u8 *)` and `reg_write(void *, u16, u8)`.
- `zd1301_demod_get_dvb_frontend(struct platform_device *pdev)` returns the frontend owned by a probed platform device.
- `zd1301_demod_get_i2c_adapter(struct platform_device *pdev)` returns the demodulator-hosted I2C adapter.

## Control Flow
When `CONFIG_DVB_ZD1301_DEMOD` is reachable, callers use the exported functions from the implementation. Otherwise, inline stubs warn and return `NULL`.

## Dependencies
Includes platform-device, DVB frontend, and media DVB frontend headers. The actual device access depends entirely on platform-provided register callbacks.

## Integration Points
Parent bridge drivers use this header to instantiate and wire the demodulator to their register transport, then retrieve the frontend and I2C adapter after platform probe.

## Risks
The callbacks are trusted by the implementation for every register access; missing, invalid, or lifetime-unsafe platform data prevents safe operation. Stub callers must handle `NULL`.

## Test/Build Signals
Build with enabled and disabled Kconfig to cover both declarations and stubs. Runtime integration should validate callback invocation, exported object retrieval after probe, and graceful failure with missing platform data.
