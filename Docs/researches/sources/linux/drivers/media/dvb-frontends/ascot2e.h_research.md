# Research: sources/linux/drivers/media/dvb-frontends/ascot2e.h

## Purpose
This header declares the public configuration structure and attach API for the Sony ASCOT2E tuner driver.

## Important APIs/data structures
- `struct ascot2e_config` contains I2C address, crystal frequency in MHz, callback private data, and an optional active-tuner callback.
- `ascot2e_attach()` attaches tuner operations to an existing DVB frontend when `CONFIG_DVB_ASCOT2E` is reachable.
- The disabled inline stub logs a Kconfig warning and returns `NULL`.

## Control flow
Compile-time control flow selects either the external attach declaration or the disabled stub through `IS_REACHABLE(CONFIG_DVB_ASCOT2E)`. Runtime control flow is in the C file.

## Dependencies
The header includes DVB frontend and I2C declarations. Callers must provide a valid frontend, configuration, and I2C adapter when calling the attach function.

## Integration points
Demodulator or board drivers include this header and call `ascot2e_attach()` after creating a frontend. The callback can be used by multi-tuner boards to notify parent routing logic before tuner access.

## Risks
The header comment says Ascot3E while the symbol and file are Ascot2E, which can confuse maintainers. Crystal frequency validity is not checked at type level. The disabled stub logs at runtime, so missing Kconfig support may only be seen when attachment is attempted.

## Test/build signals
Build signal is successful compilation with either the real symbol or stub path. Runtime signal is a non-null frontend return from `ascot2e_attach()` and subsequent frontend tuner ops being present.
