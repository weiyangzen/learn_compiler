# Research: sources/linux/drivers/media/dvb-frontends/dib3000mc.h

## Purpose
This header defines the public integration contract for the DiBcom 3000MC/P DVB-T demodulator driver. It exposes board configuration, default I2C addresses, attach/enumeration/tuner-I2C APIs, PID helpers, and a config update helper, with Kconfig-disabled stubs for the primary attach/enumeration/I2C-master APIs.

## Important APIs/data structures
- `struct dib3000mc_config` supplies AGC configuration, phase and impulse noise modes, PWM3 settings, max timing, low-noise ADC level, AGC command flags, mobile mode, and whether MPEG2 output should discard RS bytes to produce 188-byte packets.
- `DEFAULT_DIB3000MC_I2C_ADDRESS` is `16`; `DEFAULT_DIB3000P_I2C_ADDRESS` is `24`.
- Public enabled APIs include `dib3000mc_attach()`, `dib3000mc_i2c_enumeration()`, and `dib3000mc_get_tuner_i2c_master()`.
- Additional extern helpers are always declared in the visible header: `dib3000mc_pid_control()`, `dib3000mc_pid_parse()`, and `dib3000mc_set_config()`.
- Disabled stubs for attach/enumeration/tuner I2C master warn and return `NULL` or `-ENODEV`.

## Control flow
The header's main control flow is conditional compilation through `IS_REACHABLE(CONFIG_DVB_DIB3000MC)`. Enabled builds link to the implementation in `dib3000mc.c`; disabled builds compile callers against warning stubs. Runtime attach and enumeration are implemented in the C file using the provided config.

Board code typically enumerates multi-demod hardware if needed, attaches each demod with an I2C address and config, retrieves a tuner I2C master for downstream tuner attach, and then uses PID helpers when transport filtering is needed.

## Dependencies
- Includes `dibx000_common.h` for `struct dibx000_agc_config`, output/tuner I2C support types, and related DiBcom common definitions.
- Uses DVB frontend and I2C adapter types through declarations and including context.
- Kconfig reachability for `CONFIG_DVB_DIB3000MC`.

## Integration points
- Board/bridge drivers pass hardware-specific AGC, PWM, output, and mobile-mode settings through `struct dib3000mc_config`.
- Multi-demod boards use `dib3000mc_i2c_enumeration()` before attach to assign unique addresses.
- Tuner drivers can be attached behind the demod through `dib3000mc_get_tuner_i2c_master()`.
- PID helpers expose demod-side filtering controls to bridge code.

## Risks
- The config pointer is consumed directly by the implementation; it must remain valid for the lifetime of the frontend unless replaced intentionally through `dib3000mc_set_config()`.
- Disabled stubs cover only the main attach/enumeration/I2C-master functions; callers of PID/config helpers still need build/link discipline based on Kconfig.
- I2C address constants and arguments follow the driver's shifted-address convention, so board code must match the implementation's expectations.

## Test/build signals
- Compile with `CONFIG_DVB_DIB3000MC` enabled and disabled.
- Board integration tests should validate enumeration, attach, tuner I2C master retrieval, and PID helper linkage.
- Runtime validation is provided by the implementation: successful chip identification, frontend lock, transport output, and PID filtering behavior.
