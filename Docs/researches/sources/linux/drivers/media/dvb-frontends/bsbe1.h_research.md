# Research: sources/linux/drivers/media/dvb-frontends/bsbe1.h

## Purpose
`bsbe1.h` supplies board-level support for the ALPS BSBE1 DVB-S module built around an STV0299 demodulator and tuner at I2C address `0x61`. It provides demod init data, symbol-rate programming, tuner parameter programming, and an `stv0299_config`.

## Important APIs/Data Structures
- `alps_bsbe1_inittab[]` is an STV0299 register script terminated by `0xff, 0xff`.
- `alps_bsbe1_set_symbol_rate()` writes clock and ratio registers `0x13`, `0x14`, `0x1f`, `0x20`, and `0x21` based on symbol-rate ranges.
- `alps_bsbe1_tuner_set_params()` validates 950-2150 MHz input, calculates a divider in MHz units, and sends four bytes to tuner address `0x61`.
- `alps_bsbe1_config` sets demod address `0x68`, master clock 88 MHz, inversion, reinit policy, delay, init table, and symbol-rate callback.

## Control Flow
Board code includes this header and uses `alps_bsbe1_config` during STV0299 attach. During tuning, board or tuner glue can use `alps_bsbe1_tuner_set_params()` to program the tuner after opening the demod I2C gate. STV0299 calls `alps_bsbe1_set_symbol_rate()` when it needs symbol-rate-dependent demod clock/ratio programming.

## Dependencies
The header assumes STV0299 definitions and helpers are visible, especially `struct stv0299_config` and `stv0299_writereg()`. It also relies on DVB frontend property cache, I2C message/transfer APIs, and `fe->tuner_priv` holding the tuner I2C adapter.

## Integration Points
The config and callbacks are consumed by STV0299-based board drivers. The tuner callback uses `fe->ops.i2c_gate_ctrl()` when present and sends the PLL bytes through `fe->tuner_priv`, so correct frontend private wiring is required.

## Risks
The tuner callback opens the I2C gate but does not explicitly close it after `i2c_transfer()`, so callers depend on surrounding demod/tuner flow to restore gate state. Frequency units are expected in kHz; mismatched callers will compute a wrong divider. Static header definitions can create duplicate symbols per includer. Symbol-rate thresholds are hard-coded and may not generalize to related modules.

## Test/Build Signals
Build with STV0299 board code that includes this header. Runtime signals include successful STV0299 init table writes, symbol-rate callback register updates across low and high symbol rates, tuner I2C transfer returning 1, and lock over the accepted 950-2150 MHz range.
