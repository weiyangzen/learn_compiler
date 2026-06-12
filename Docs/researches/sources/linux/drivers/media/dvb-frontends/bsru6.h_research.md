# Research: sources/linux/drivers/media/dvb-frontends/bsru6.h

## Purpose
`bsru6.h` provides board-support definitions for the ALPS BSRU6 DVB-S module using the STV0299 demodulator and a tuner at I2C address `0x61`. It contains the demod init script, symbol-rate programming callback, tuner PLL programming callback, and STV0299 config data.

## Important APIs/Data Structures
- `alps_bsru6_inittab[]` is the STV0299 initialization table, including FEC thresholds, output mode, lock/error control, and terminator `0xff, 0xff`.
- `alps_bsru6_set_symbol_rate()` chooses ACLK/BCLK values from symbol-rate ranges and writes ratio bytes into STV0299 registers.
- `alps_bsru6_tuner_set_params()` validates satellite IF frequency, calculates a rounded 125 kHz divider, builds a four-byte PLL buffer, and writes it to tuner address `0x61`.
- `alps_bsru6_config` sets demod address `0x68`, 88 MHz MCLK, inversion, lock output mode, 13V voltage output selection, min delay, init table, and symbol-rate callback.

## Control Flow
Board code includes the header and passes `alps_bsru6_config` to STV0299 attach. During a tune, the tuner callback reads `fe->dtv_property_cache.frequency`, computes band/control bytes, opens the I2C gate if available, and performs a single I2C write. The STV0299 core calls the symbol-rate callback as part of demod programming.

## Dependencies
The header depends on STV0299 types/macros and `stv0299_writereg()`, DVB frontend property structures, and I2C transfer APIs. It expects `fe->tuner_priv` to point at an `i2c_adapter`.

## Integration Points
This file is included directly by board drivers that know they have an ALPS BSRU6 module. It integrates with STV0299 demod code through `struct stv0299_config` and with tuner hardware through the local `alps_bsru6_tuner_set_params()` helper.

## Risks
The tuner I2C gate is opened but not closed by this callback. Frequency and divider calculations are specific to the BSRU6 module and will be wrong for other tuner variants. Header-level `static` data/function definitions can create multiple private copies. The raw init table is not self-validating.

## Test/Build Signals
Build signals are successful STV0299 board compilation. Runtime signals include init table replay, `alps_bsru6_tuner_set_params()` returning 0 for valid frequencies and `-EINVAL` outside 950-2150 MHz, successful symbol-rate register writes, and frontend lock with `STV0299_LOCKOUTPUT_1` wiring.
