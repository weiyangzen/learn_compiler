# Research: sources/linux/drivers/media/dvb-frontends/stv090x.h

## Purpose
`stv090x.h` is the public integration header for the STV0900/STV0903 DVB-S/DVB-S2/DSS frontend driver. It defines board-facing configuration enums, `struct stv090x_config`, and the `stv090x_attach()` entry point or disabled-driver stub.

This header is the contract between board/tuner code and the demodulator implementation in `stv090x.c`.

## Important APIs/Data Structures
The key API is:

- `stv090x_attach(struct stv090x_config *config, struct i2c_adapter *i2c, enum stv090x_demodulator demod)`: available when `CONFIG_DVB_STV090x` is reachable. It returns a `struct dvb_frontend *` or `NULL`.

When the driver is not reachable, the inline `stv090x_attach()` stub logs a Kconfig warning and returns `NULL`. The stub takes a `const struct stv090x_config *`, while the real declaration takes a mutable pointer because the driver writes callback fields back into the config.

Important enums define board-visible configuration:

- `enum stv090x_demodulator`: selects demodulator path 0 or path 1.
- `enum stv090x_device`: selects STV0903 or STV0900.
- `enum stv090x_mode`: selects dual or single demodulator/LDPC mode.
- `enum stv090x_tsmode`: selects serial punctured, serial continuous, parallel punctured, or DVB-CI TS output.
- `enum stv090x_clkmode`: selects internal CLKI or external XTALI clocking.
- `enum stv090x_i2crpt`: selects I2C repeater level.
- `enum stv090x_adc_range`: selects ADC input range.

`struct stv090x_config` is the central configuration object. It contains chip identity, demod mode/path, clock, I2C address, TS modes and TS clocks, TEI behavior, repeater level, tuner baseband gain, ADC ranges, DiSEqC envelope behavior, tuner callback function pointers, optional tuner I2C lock callback, a GPIO callback slot written by the driver, and an I2C-client-to-frontend callback slot written by the driver.

## Control Flow
Board code fills `struct stv090x_config` and calls `stv090x_attach()` with an I2C adapter and demodulator path. The implementation stores the config pointer directly in `struct stv090x_state`, so the config object must remain valid for the frontend lifetime.

During setup and initialization, `stv090x.c` reads the configuration to choose the chip model, dual/single mode, clock mode, I2C address, repeater level, ADC ranges, TS modes, TS rates, TEI settings, and DiSEqC envelope behavior. It calls tuner callbacks when opening the repeater gate, tuning, checking lock, sleeping, waking, or setting tuner-specific parameters.

The implementation also writes back integration callbacks:

- `config->set_gpio` is assigned to the driver's GPIO register helper after setup.
- `config->get_dvb_frontend` is assigned in the I2C probe path so platform code can recover the frontend from an I2C client.

## Dependencies
The header references kernel/DVB types without including all defining headers itself. It uses `u8`, `u32`, `bool`, `struct dvb_frontend`, `struct i2c_adapter`, `struct i2c_client`, and `enum tuner_mode`. In practice the implementation and includers must provide the relevant Linux and DVB headers.

The preprocessor gate depends on `CONFIG_DVB_STV090x` and `IS_REACHABLE()`.

The tuner callback type `enum tuner_mode` is used by `tuner_set_mode()` and comes from tuner-related DVB/media headers included by users of this header or by the implementation path.

## Integration Points
The most important integration point is board support code. Board code supplies the physical chip configuration, tuner callbacks, and optional external I2C locking. The driver uses those callbacks instead of directly owning a specific tuner model.

The header integrates with the Linux DVB frontend API by returning `struct dvb_frontend *` and using frontend objects in all tuner/GPIO callbacks.

The TS mode fields integrate the demodulator with downstream MPEG-TS consumers by selecting the electrical/format behavior of path 1 and path 2.

The conditional stub integrates with Kconfig by allowing callers to compile when the driver is disabled, while still receiving a `NULL` frontend at runtime.

## Risks
`struct stv090x_config` is mutable from the driver's perspective. Because the implementation stores callback results back into the same config object, sharing a single config instance across unexpected contexts can cause surprising side effects.

The header documents defaults in comments for `xtal`, `address`, tuner baseband gain, and ADC ranges, but defaulting is only partly enforced in `stv090x.c`. Callers should still initialize the structure deliberately.

Callback contracts are implicit. Frequency units, bandwidth units, lock status semantics, and whether callbacks may sleep are not documented in the header.

The disabled-driver inline signature differs in `const` qualification from the real attach declaration. This is usually harmless, but it can hide mutation expectations from code compiled with the driver disabled.

## Test/Build Signals
The compile-time signal is the `IS_REACHABLE(CONFIG_DVB_STV090x)` guard around the real attach declaration. Consumers should compile with the driver built-in, as a module, and disabled to verify both real and stub paths.

Runtime integration signals include successful attach returning a non-NULL frontend, tuner callbacks being called through the expected gate sequence, GPIO callback publication through `config->set_gpio`, and I2C-probe users receiving `config->get_dvb_frontend`.

Because this header contains no executable tests, validation is mainly compile coverage and board-level DVB frontend bring-up.
