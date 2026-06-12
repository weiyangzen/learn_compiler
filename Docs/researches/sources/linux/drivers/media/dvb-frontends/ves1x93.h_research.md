# Research: sources/linux/drivers/media/dvb-frontends/ves1x93.h

## Purpose
Provides the configuration structure and attach declaration for the VES1893/VES1993 DVB-S demodulator driver.

## Important APIs/Data Structures
- `struct ves1x93_config` includes `demod_address`, crystal input `xin`, and `invert_pwm`.
- `ves1x93_attach(const struct ves1x93_config *config, struct i2c_adapter *i2c)` is the board-facing constructor for a DVB frontend.
- The disabled stub logs a Kconfig warning and returns `NULL`.

## Control Flow
Consumers include this header and call `ves1x93_attach()` during board/frontend setup. The real implementation probes the demodulator and fills frontend operations; the stub prevents unresolved symbols when the driver is not built.

## Dependencies
Includes `linux/dvb/frontend.h` and relies on `IS_REACHABLE(CONFIG_DVB_VES1X93)`.

## Integration Points
The config values feed the demodulator implementation's I2C address, symbol-rate math, and PWM inversion bit during initialization. Tuner and satellite frontend setup is completed after attach by the caller or DVB framework.

## Risks
The implementation stores the config pointer, so config lifetime must exceed frontend lifetime. Invalid `xin` values affect timing and symbol-rate calculations.

## Test/Build Signals
Build both enabled and disabled Kconfig variants. Runtime integration should verify attach succeeds only for supported identity registers and that `invert_pwm` affects register `0x05` programming.
