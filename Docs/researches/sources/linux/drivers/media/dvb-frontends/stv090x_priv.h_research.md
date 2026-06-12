# Research: sources/linux/drivers/media/dvb-frontends/stv090x_priv.h

## Purpose
`stv090x_priv.h` defines the private vocabulary and runtime state used by `stv090x.c`. It contains debug macros, path-aware register access macros, bitfield helpers, search thresholds, internal enums, tuning-table structures, shared chip state, and per-frontend state.

This header is not a board-facing interface. It is the driver's internal model for acquisition, tracking, signal reporting, and dual-demodulator coordination.

## Important APIs/Data Structures
Important macros include:

- `dprintk(level, prefix, format, ...)`: verbosity-controlled kernel logging. It references the module-global `verbose` variable from `stv090x.c`.
- `STV090x_READ_DEMOD(state, reg)` and `STV090x_WRITE_DEMOD(state, reg, data)`: choose `STV090x_P1_*` or `STV090x_P2_*` register names according to `state->demod`.
- `STV090x_ADDR_OFFST(state, x)`: selects the opposite path's register address family for some cross-path operations.
- `STV090x_SETFIELD`, `STV090x_GETFIELD`, `STV090x_SETFIELD_Px`, and `STV090x_GETFIELD_Px`: update or extract bitfields using offset/width macros generated in `stv090x_reg.h`.
- `MAKEWORD16`, `MSB`, and `LSB`: small register packing helpers.
- `STV090x_SEARCH_AGC2_TH(ver)`: cut-revision dependent blind-search AGC2 threshold.

Important enums model driver state:

- `enum stv090x_signal_state`: acquisition result states such as no AGC, no carrier, no data, data ok, range ok, or out of range.
- `enum stv090x_fec`, `enum stv090x_modulation`, `enum stv090x_frame`, `enum stv090x_pilot`, `enum stv090x_rolloff`, and `enum stv090x_inversion`: decoded signal properties and requested acquisition settings.
- `enum stv090x_modcod`: DVB-S2 MODCOD values from dummy PL frame through QPSK/8PSK/16APSK/32APSK code rates.
- `enum stv090x_search`: DSS, DVB-S1, DVB-S2, or auto search mode.
- `enum stv090x_algo`: blind, cold, or warm search algorithm.
- `enum stv090x_delsys`: internal delivery-system result.

Important structures are:

- `struct stv090x_long_frame_crloop` and `struct stv090x_short_frame_crloop`: carrier-loop tuning-table rows indexed by MODCOD/modulation, pilot state, symbol-rate bucket, frame length, and chip cut.
- `struct stv090x_reg`: register address/data pair for init tables.
- `struct stv090x_tab`: real-value/readback lookup-table row for signal strength and C/N interpolation.
- `struct stv090x_internal`: shared per-chip state, including I2C identity, demod/tuner locks, cached master clock, chip cut revision, and user count.
- `struct stv090x_state`: per-frontend state, including chip/path identity, I2C/config/frontend pointers, cached signal properties, requested frequency/symbol rate, tuner bandwidth, search range, and lock timeouts.

## Control Flow
The macros in this header shape nearly every implementation path in `stv090x.c`. Register accesses flow through `STV090x_READ_DEMOD()` and `STV090x_WRITE_DEMOD()` whenever the code targets the currently selected demodulator path. Common registers use raw `stv090x_read_reg()`/`stv090x_write_reg()`.

Bitfield writes follow a read-modify-write pattern: the implementation reads a register into `reg`, calls a `STV090x_SETFIELD*` macro to alter the relevant bits, then writes the register back. Field extraction follows the corresponding `STV090x_GETFIELD*` macros.

`struct stv090x_state` persists across frontend operations. `stv090x_search()` fills frequency, symbol rate, search mode, algorithm, and delivery-system intent. The deeper acquisition code updates decoded delivery system, FEC, modulation, MODCOD, pilot, frame length, rolloff, inversion, tuner bandwidth, and timeouts. Metrics and status callbacks read from both hardware registers and these cached fields.

`struct stv090x_internal` is allocated once per physical chip and shared by multiple frontend states when STV0900 dual mode is active. Its locks coordinate shared demodulator register access and tuner I2C-gate use, while `num_used` drives lifetime management.

## Dependencies
This header depends on `<media/dvb_frontend.h>` and on names defined in `stv090x.h` and `stv090x_reg.h` when included by `stv090x.c`. Its macros require the implementation to provide `stv090x_read_reg()`, `stv090x_write_reg()`, `verbose`, and the generated register symbols.

The path-aware macros rely on the naming convention in `stv090x_reg.h`: every demodulator-local register must have `STV090x_P1_<name>` and `STV090x_P2_<name>` definitions, and every path-local field must have `STV090x_OFFST_Px_<field>` and `STV090x_WIDTH_Px_<field>`.

The state structures depend on Linux kernel types such as `u8`, `u16`, `u32`, `s32`, `struct mutex`, `struct i2c_adapter`, and `struct dvb_frontend`, provided by the surrounding implementation includes.

## Integration Points
The main integration point is `stv090x.c`, which includes this header after `stv090x.h` and `stv090x_reg.h`.

`struct stv090x_state.frontend.demodulator_priv` links DVB frontend callbacks back to the private driver state. `struct stv090x_state.config` links private state back to board/tuner callbacks.

`struct stv090x_internal.demod_lock` and `tuner_lock` integrate the two demodulator paths by serializing shared chip setup/power transitions and tuner gate usage.

The enums create the translation boundary between Linux DVB frontend properties and hardware-specific register programming. For example, Linux delivery-system properties map into `enum stv090x_delsys` and `enum stv090x_search`, while hardware MODCOD and status fields map back into state enums for tracking optimization and reporting.

## Risks
The bitfield macros do not validate `val` width. Passing an oversized value can spill bits into neighboring fields before masking at the target position.

`STV090x_READ_DEMOD()` and `STV090x_WRITE_DEMOD()` depend on preprocessor token pasting. Misspelled register base names fail at compile time, but wrong path assumptions produce valid accesses to the wrong register bank.

`STV090x_ADDR_OFFST()` selects the opposite-looking register family relative to the other demod macros. Any new use needs careful review against the hardware addressing convention.

`dprintk()` depends on a global `verbose` symbol, so this private header is tightly coupled to one implementation file layout.

State fields mix requested settings, hardware-derived results, and algorithm scratch values. Reusing a field before it is refreshed can create stale-state bugs, especially across failed searches, sleep/wakeup, or blind-search fallback.

## Test/Build Signals
Compile testing is the main signal for macro correctness. The implementation exercises token-pasted register names heavily; missing register or field definitions in `stv090x_reg.h` should fail compilation.

Runtime signals for this header's abstractions are dual-demod correctness, absence of cross-path register corruption, stable lock behavior across warm/cold/blind searches, correct signal-property reporting, and clean shared-state lifetime as frontends attach and release.

There are no standalone tests for this private header. Any change should be validated through `stv090x.c` build coverage and hardware behavior.
