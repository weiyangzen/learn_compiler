# Research: sources/linux/drivers/media/dvb-frontends/stv0900_priv.h

## Purpose

`stv0900_priv.h` is the private driver contract shared by STV0900 implementation files. It defines debug and bit-manipulation macros, lookup-table types, hardware/search/result enums, initialization/search/result/internal state structs, and prototypes for cross-file helper functions. It is not intended as a board-driver API; public consumers should use `stv0900.h`.

## Important APIs/Data Structures

- Utility macros include `INRANGE()`, `MAKEWORD()`, `LSB()`, `MSB()`, `TRUE`, `FALSE`, and `dprintk()`.
- Lookup data is represented by `struct stv000_lookpoint` and `struct stv0900_table`, with `STV0900_MAXLOOKUPSIZE` fixed at 500 points.
- Driver status enums include `fe_stv0900_error`, `fe_stv0900_signal_type`, `fe_stv0900_search_state`, and `fe_stv0900_ldpc_state`.
- Hardware/search enums cover demod path, demod mode, TS clock mode, delivery/search standard, search algorithm, modulation, DVB-S2 modcode, FEC, frame length, pilot state, rolloff, IQ search/inversion, and DiSEqC mode.
- `struct stv0900_init_params` is the internal normalized form of board configuration used during initialization.
- `struct stv0900_search_params` describes one search request before it is copied into the persistent internal fields.
- `struct stv0900_signal_info` stores lock result, tuned frequency/symbol rate, detected standard/FEC/modcode/modulation/pilot/frame/rolloff/spectrum, and measured power/CN/BER.
- `struct stv0900_internal` stores chip-wide shared state, including clocks, demod mode, per-path frequency/bandwidth/symbol-rate/search/result arrays, tuner types, I2C identity, chip ID, TS config pointer, error state, and dual-demod reference count.
- `struct stv0900_state` stores one DVB frontend path and points to the shared internal state plus public config and I2C adapter.
- Extern prototypes expose register helpers, tuner helpers, search helpers, modcode controls, carrier-loop selectors, standard detection, and auto-tuner helpers.

## Control Flow

This header has no executable flow, but it defines the state machine vocabulary used by the core and acquisition algorithm. Attach/init code fills `stv0900_init_params`, creates or reuses `stv0900_internal`, and installs one `stv0900_state` per frontend. Search code copies frontend cache values into per-demod fields in `stv0900_internal`, calls acquisition helpers, and reads back `result[demod]`. Metric/status code interprets enums such as `STV0900_DVBS2_FOUND`, `STV0900_DVBS_FOUND`, `STV0900_RANGEOK`, and `STV0900_SEARCH_FAILED`.

## Dependencies

The header includes `<linux/i2c.h>` for `struct i2c_adapter` and relies on public DVB frontend declarations being visible to translation units that use prototypes containing `struct dvb_frontend`. It depends on `stv0900.h` for `struct stv0900_config` and `struct stv0900_reg` in contexts where `struct stv0900_state` and `struct stv0900_init_params` are fully used. Register-label prototypes rely on constants from `stv0900_reg.h` in callers, though this header does not include that register map itself.

## Integration Points

`stv0900_priv.h` is the central integration point among `stv0900_core.c`, the static data in `stv0900_init.h`, and other STV0900 algorithm files. The public attach path bridges from `struct stv0900_config` into `struct stv0900_init_params`, then into `struct stv0900_internal`. The register helper prototypes create a shared low-level access layer for all implementation files. The enums also translate between DVB frontend concepts and STV0900-specific hardware states, including DVB-S/S2/DSS standards, modcodes, rolloff, IQ inversion, and DiSEqC operation.

## Risks

Several macros are weakly typed and can evaluate arguments more than once, especially `INRANGE()`, so callers should avoid side effects. Boolean-like `TRUE`/`FALSE` are custom integer expressions rather than standard `bool`. The large `struct stv0900_table` embeds storage for 500 points even when small tables are used, which is simple but wasteful for static data. `struct stv0900_internal` shares mutable state across demod paths and relies on external reference counting and serialization. Many enum values are hardware-facing, so changing numeric order can break register programming or board configuration assumptions.

## Test/Build Signals

Build signals include successful compilation of all STV0900 implementation files against these enums, structs, and prototypes without duplicate public/private definition conflicts. Runtime signals include correct sharing of `struct stv0900_internal` for dual demod mode, correct per-demod isolation of search/result arrays, accurate mapping of hardware state to lock/search results, and valid table interpolation through `struct stv0900_table`. Static analysis should flag any side-effecting macro arguments, unchecked shared-state access, or mismatches between public config numeric values and private enum values.
