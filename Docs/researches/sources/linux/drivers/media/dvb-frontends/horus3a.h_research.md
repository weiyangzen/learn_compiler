# Research: sources/linux/drivers/media/dvb-frontends/horus3a.h

## Purpose
`horus3a.h` defines the configuration and attach interface for the Sony HORUS3A satellite tuner.

## Important APIs/Data Structures
`struct horus3a_config` contains the tuner I2C address, oscillator frequency in MHz, optional callback private pointer, and optional callback used to notify parent hardware which tuner is active. `horus3a_attach()` attaches the tuner to a frontend.

## Control Flow
The header switches between an external attach declaration and an inline disabled-driver stub based on `CONFIG_DVB_HORUS3A`.

## Dependencies
It includes Linux DVB frontend and I2C headers. The implementation in `horus3a.c` consumes the config fields directly.

## Integration Points
Board or bridge drivers include this header when adding HORUS3A tuner support behind a demodulator.

## Risks
The attach documentation incorrectly names `helene_config`, which can confuse users of the API. The implementation shifts `i2c_address >> 1`, so callers must provide the address in the expected 8-bit style.

## Test/Build Signals
Enabled builds should resolve `horus3a_attach`; disabled builds compile with the stub. Integration tests should pass representative configs and verify callback invocation during tuning.
