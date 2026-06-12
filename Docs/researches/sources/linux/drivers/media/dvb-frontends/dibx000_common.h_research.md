# Research: sources/linux/drivers/media/dvb-frontends/dibx000_common.h

## Purpose

`dibx000_common.h` defines shared DiBcom demodulator infrastructure used by multiple frontend drivers. It provides I2C-master interfaces, AGC and PLL/bandwidth configuration shapes, band and output-mode constants, tune-state/status conventions, frontend channel-status context, GPIO/subband board descriptors, and data-bus access flags.

## Important APIs/Data Structures

`enum dibx000_i2c_interface` names tuner and GPIO-backed I2C routing targets. `struct dibx000_i2c_master` stores the child adapters, parent adapter/address, selected interface, base register, transfer buffers, and lock used by `dibx000_common.c`.

`struct dibx000_agc_config` models AGC thresholds, split ranges, slopes, alpha/beta parameters, WBD settings, and band applicability. `struct dibx000_bandwidth_config` models internal/sampling clocks, PLL controls, SAD config, IF frequency, timing frequency, and crystal frequency.

`enum frontend_tune_state` and `struct dvb_frontend_parametersContext` define the shared staged tuning vocabulary and cached TPS/channel status fields. Output, input, band, data-bus, callback-time, and FE status macros provide common numeric contracts across DiB drivers.

`struct dibGPIOFunction` and `struct dibSubbandSelection` describe board-level GPIO actions and frequency-dependent subband selection.

## Control Flow

This header has no executable control flow. It establishes the states and constants that driver implementations use to sequence tuner, AGC, and demod tuning; choose MPEG/diversity output modes; route I2C transactions; and describe board GPIO/subband actions.

## Dependencies

The header assumes Linux kernel and media frontend type definitions are available in translation units that include it, especially `struct i2c_adapter`, `struct i2c_msg`, `struct mutex`, and DVB frontend types. Its declared functions are implemented in `dibx000_common.c`.

## Integration Points

DiB8000 and DiB9000 public headers include this file for common configuration and control vocabulary. Frontend implementations call the declared I2C-master helpers. Board drivers fill AGC, bandwidth, GPIO, and subband structures and pass them through chip-specific config structs.

## Risks

Many constants are hardware protocol values; changing them breaks ABI-like contracts between board files, frontend drivers, and firmware. `BAND_OF_FREQUENCY()` is a macro with chained comparisons that should be read carefully because lower frequency thresholds appear before some higher-band names. The I2C master structure exposes buffers and adapters directly, so lifecycle and locking must remain consistent with `dibx000_common.c`.

## Test/Build Signals

Build signals include successful compilation of DiB8000/DiB9000 users and symbol resolution for the declared helper functions. Runtime signals are correct adapter routing, stable tune-state transitions, correct output-mode programming, and board GPIO/subband behavior matching the supplied descriptors.
