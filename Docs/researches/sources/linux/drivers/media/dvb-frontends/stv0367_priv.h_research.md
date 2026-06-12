# Research: sources/linux/drivers/media/dvb-frontends/stv0367_priv.h

## Purpose
`stv0367_priv.h` defines private utility macros, terrestrial/cable enums, and cable signal-info structures used by the STV0367 implementation. It captures chip-specific state-machine names, transport-stream modes, clock polarity, IF/IQ modes, bandwidth values, QAM sizes, and acquisition result states.

## Important APIs/Data Structures
- Utility macros include `TRUE`, `FALSE`, `NULL`, `MAX`, `MIN`, `INRANGE`, `MAKEWORD`, `LSB`, `MSB`, and `MMSB`.
- Terrestrial enums include `stv0367_ter_signal_type`, `stv0367_ts_mode`, `stv0367_clk_pol`, `stv0367_ter_bw`, `stv0367_ter_mode`, `stv0367_ter_hierarchy`, `stv0367_ter_if_iq_mode`, and `stv0367_ter_force`.
- Cable enums include `stv0367cab_mod` for QAM sizes and `stv0367_cab_signal_type` for acquisition progress/failure states.
- `struct stv0367_cab_signal_info` models a cable lock result with frequency, symbol rate, modulation, inversion, RF power, carrier-to-noise, and BER fields.

## Control Flow
This header has no functions. The enum values drive switch statements and state comparisons in `stv0367.c`, including terrestrial lock result handling, TS output setup, cable QAM programming, and QAM FSM status mapping.

## Dependencies
- Intended for inclusion by `stv0367.c` alongside `stv0367.h`, `stv0367_defs.h`, and `stv0367_regs.h`.
- Public `struct stv0367_config` stores some of these enum values as plain integers, so board code must use matching numeric values.
- Several older/vendor enum blocks are disabled with `#if 0`, documenting unused concepts without compiling them.

## Integration Points
- `stv0367ter_set_frontend()` maps DVB properties into `stv0367_ter_*` enums.
- `stv0367cab_set_frontend()` maps DVB QAM modulation into `stv0367cab_mod`.
- `stv0367cab_read_status()` and `stv0367cab_algo()` use `stv0367_cab_signal_type` to translate QAM FSM progress into DVB status flags.
- TS and clock enums are consumed by both terrestrial and cable initialization paths.

## Risks
- Redefining `NULL`, `MAX`, and `MIN` in a private header can conflict with kernel conventions or other includes.
- Generic macro names such as `INRANGE`, `LSB`, and `MSB` can collide in broader include contexts.
- `struct stv0367_cab_signal_info` appears unused in the current implementation, so it may be stale relative to active code.
- The public config does not type-check enum values, making invalid TS/clock/IF modes possible.

## Test/Build Signals
- Build coverage should catch macro redefinition warnings or enum mismatches when included with kernel headers.
- Static analysis can identify unused private types and validate all enum values used by `stv0367.c` switch statements are handled.
- Board-level tests should exercise each configured TS mode, clock polarity, and IF/IQ mode to confirm enum values match hardware expectations.
