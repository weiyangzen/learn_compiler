# Research: sources/linux/drivers/media/dvb-frontends/helene.h

## Purpose
`helene.h` defines configuration and attach APIs for the Sony HELENE CXD2858ER tuner.

## Important APIs/Data Structures
`enum helene_xtal` lists supported crystal frequencies: 16, 20.5, 24, and 41 MHz. `struct helene_config` contains the I2C address, legacy `xtal_freq_mhz`, optional tuner-selection callback and private data, selected `xtal`, and frontend pointer for I2C probe usage. Public APIs are `helene_attach()` for terrestrial/cable and `helene_attach_s()` for satellite.

## Control Flow
The header provides real declarations when `CONFIG_DVB_HELENE` is reachable and warning stubs returning `NULL` otherwise.

## Dependencies
It depends on Linux DVB frontend and I2C declarations. Runtime behavior is implemented in `helene.c`.

## Integration Points
Board drivers populate `helene_config` and attach the tuner to an existing demodulator frontend. I2C-board registration also passes the frontend through `.fe` in platform data.

## Risks
Both `xtal_freq_mhz` and `xtal` exist; the implementation uses `xtal`, so callers that only fill the legacy MHz field may get invalid setup. Disabled stubs require caller-side `NULL` checks.

## Test/Build Signals
Build tests should cover enabled and disabled Kconfig paths. Integration should instantiate both `helene_attach()` and `helene_attach_s()` with each supported `helene_xtal` value.
