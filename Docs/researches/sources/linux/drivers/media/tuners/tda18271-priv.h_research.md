# Research: sources/linux/drivers/media/tuners/tda18271-priv.h

## Purpose
This private header defines the TDA18271 internal register map, private state, debug helpers, map types, and cross-file function prototypes shared by the common, frontend, and maps implementation files.

## Important APIs/Data Structures
- `R_ID` through `R_EB23` define the 39-byte register cache layout.
- `struct tda18271_rf_tracking_filter_cal` stores default and calibrated RF tracking filter points plus interpolation coefficients.
- `struct tda18271_priv` stores cached registers, hybrid tuner list entry, I2C props, mode, role, gate, revision ID, output options, small-I2C mode, calibration state, maps, standard map, mutex, IF, frequency, and bandwidth.
- Debug masks `DBG_INFO`, `DBG_MAP`, `DBG_REG`, `DBG_ADV`, and `DBG_CAL` control logging.
- Prototypes expose common register helpers, map lookups, PLL calculations, and frequency-dependent calculations across source files.

## Control Flow
This header does not execute code directly, but it defines the data carried across the full TDA18271 driver. Attach and tune paths mutate `struct tda18271_priv`; common helpers update `tda18271_regs`; map helpers read `priv->maps`; frontend callbacks serialize with `priv->lock` and use the cached state for get operations.

## Dependencies
It includes kernel core types, mutex support, `tuner-i2c.h`, and the public `tda18271.h`. It requires all TDA18271 implementation objects to be built together so declared functions are resolved.

## Integration Points
The private state is stored in `fe->tuner_priv` and managed by hybrid tuner instance helpers. Register constants are shared by all implementation files, making this the internal ABI between map calculations, I2C writes, and frontend control flow.

## Risks
Because this header centralizes shared state, changes can affect all TDA18271 files. Register indices must match hardware and cache size. Debug macros assume a local `priv` variable in many call sites. Hybrid list membership and private mutex usage must stay consistent to avoid shared-state races.

## Test/Build Signals
Build signals include all prototypes matching their definitions and debug macros compiling in every call context. Runtime signals include stable shared tuner reuse, no register-cache out-of-bounds access, and coherent debug prefixes containing adapter, address, and master/slave role.
