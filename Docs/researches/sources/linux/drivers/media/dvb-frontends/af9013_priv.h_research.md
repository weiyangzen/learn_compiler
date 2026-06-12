# Research: sources/linux/drivers/media/dvb-frontends/af9013_priv.h

## Purpose
This private header supplies AF9013 internal declarations, firmware name, register-mask data structures, and large initialization/calibration tables used only by `af9013.c`.

## Important APIs/data structures
- `AF9013_FIRMWARE` names the required firmware file `dvb-fe-af9013.fw`.
- `struct af9013_reg_mask_val` models register update entries with address, mask, and value.
- `struct af9013_coeff` maps crystal clock and bandwidth to 24-byte CFOE coefficient blocks.
- `coeff_lut`, `demod_init_tab`, and many `tuner_init_tab_*` arrays provide precomputed hardware programming sequences.

## Control flow
The header itself has no executable control flow. `af9013_init()` iterates `demod_init_tab`, selects one tuner table according to `state->tuner`, and applies entries with `regmap_update_bits()`. `af9013_set_frontend()` searches `coeff_lut` by clock and bandwidth before bulk-writing coefficients.

## Dependencies
It includes DVB frontend definitions, integer-log math, AF9013 public configuration, firmware loading, I2C mux support, `math64`, and regmap. It must stay in sync with register addresses and tuner IDs used by `af9013.c`.

## Integration points
The tables are the hardware contract between generic DVB operations and the AF9013 firmware/register map. New tuner support requires adding a public tuner ID, a private table, and a selection case in `af9013_init()`.

## Risks
The table data is opaque and hardware-specific; single-byte errors can cause silent tuning failures. Coefficient coverage is limited to known clock and bandwidth combinations, so unsupported clock values fail at tuning or init. Because this is a header with large `static const` arrays, including it from more than one C file would duplicate data.

## Test/build signals
Build signal is successful compilation of `af9013.c` with all table symbols resolved. Runtime signals are successful firmware boot, init-table application without regmap errors, and correct tuning for each supported tuner/clock/bandwidth combination.
