# Research: sources/linux/drivers/media/dvb-frontends/stv0900_init.h

## Purpose

`stv0900_init.h` provides static calibration, initialization, and carrier-loop optimization data for the STV0900 demodulator driver. It is included by `stv0900_core.c` so the core can program the chip after reset, convert raw hardware measurements into RF/SNR-like values, and select tuned carrier-loop settings for chip revision, symbol rate, modulation, modcode, pilot state, and frame length.

## Important APIs/Data Structures

- `stv0900_s2_cn` is a `struct stv0900_table` lookup table mapping DVB-S2 normalized noise register values to C/N values in tenths of dB.
- `stv0900_rf` is a `struct stv0900_table` lookup table mapping AGC register readings to approximate RF level values in dBm.
- `struct stv0900_car_loop_optim` stores long-frame carrier-loop values per DVB-S2 modcode, pilot state, and symbol-rate bucket.
- `struct stv0900_short_frames_car_loop_optim` stores short-frame carrier-loop values for cut 1.2 and cut 2.0 devices per modulation and symbol-rate bucket.
- `struct stv0900_short_frames_car_loop_optim_vs_mod` stores cut 3.0 short-frame carrier-loop values per modulation and symbol-rate bucket.
- `FE_STV0900_S2CarLoop`, `FE_STV0900_S2CarLoopCut20`, `FE_STV0900_S2APSKCarLoopCut20`, `FE_STV0900_S2LowQPCarLoopCut20`, `FE_STV0900_S2ShortCarLoop`, `FE_STV0900_S2CarLoopCut30`, `FE_STV0900_S2APSKCarLoopCut30`, `FE_STV0900_S2LowQPCarLoopCut30`, and `FE_STV0900_S2ShortCarLoopCut30` are the optimization tables consumed by the core.
- `STV0900_InitVal[181][2]` is the base register/value initialization sequence.
- `STV0900_Cut20_AddOnVal[32][2]` is an add-on register/value sequence for newer chip cuts.

## Control Flow

The header itself has no functions, but its data is central to core control flow. During initialization, `stv0900_initialize()` iterates over all `STV0900_InitVal` entries and writes each register/value pair. If the chip ID indicates a newer cut, it also writes every `STV0900_Cut20_AddOnVal` entry. During metric reads, `stv0900_get_rf_level()` and `stv0900_carr_get_quality()` binary-search/interpolate over `stv0900_rf` and `stv0900_s2_cn`. During DVB-S2 setup, `stv0900_get_optim_carr_loop()` and `stv0900_get_optim_short_carr_loop()` select rows and columns from the carrier-loop tables.

## Dependencies

The file includes `stv0900_priv.h` for `struct stv0900_table`, lookup-point definitions, and the STV0900 enums used in table keys. It depends on register constants such as `R0900_P1_DMDCFGMD` and `R0900_GAINLLR_NF4`, which are available to the including translation unit through `stv0900_reg.h` in `stv0900_core.c`. Because these are `static const` definitions in a header, each translation unit that includes the file gets its own private copy; the current intended consumer is the core driver.

## Integration Points

The base and cut-specific initialization arrays are the bridge between reset hardware and usable frontend operation. The lookup tables integrate with `read_signal_strength()` and `read_snr()` user-facing DVB metrics. The carrier-loop tables integrate with search/tracking logic that adapts to chip cut (`chip_id`), DVB-S2 modcode, modulation, pilot presence, and symbol-rate range. The values also encode hardware policy such as disabling DSS modes and puncture rate 6/7 in the base initialization sequence.

## Risks

Table sizes are hard-coded in core loops (`181` and `32`) rather than derived at each use, so adding/removing rows requires synchronized code changes. The lookup tables assume sorted monotonic register values suitable for interpolation; reordering or inserting out-of-family points can skew metrics. Carrier-loop row lookup has fallback indexes for unknown modcodes, which avoids crashes but can silently choose poor tracking parameters. Register values are magic hardware constants, so accidental edits are difficult to validate without hardware and can produce degraded lock behavior rather than compile errors.

## Test/Build Signals

Compile coverage should confirm all enum names, table types, and `R0900_*` register constants resolve in the including driver. Runtime signals include successful post-reset initialization, chip-cut-specific add-on writes for eligible chip IDs, stable lock acquisition across low and high symbol-rate DVB-S2 carriers, plausible RF level and SNR readings, and no regressions in short-frame or APSK modcode tracking. Hardware tests should include at least one pre-cut-2.0 path, cut-2.0 behavior, and cut-3.0 carrier-loop selection when available.
