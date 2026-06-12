# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/calib.h

## Purpose

`calib.h` is the public header for DVM runtime calibration routines. It exposes sensitivity and chain-noise calibration entry points to the rest of the driver and pulls in the private driver state and firmware command ABI needed by those declarations.

The file is intentionally small: implementation lives in `calib.c`, while command payload definitions and constants live in `commands.h`.

## Important APIs/Data Structures

The header declares four functions:

- `iwl_chain_noise_calibration(struct iwl_priv *priv)` accumulates beacon statistics, detects active RX chains, computes gain deltas, and sends chain-noise calibration data.
- `iwl_sensitivity_calibration(struct iwl_priv *priv)` updates OFDM/CCK sensitivity thresholds from firmware statistics.
- `iwl_init_sensitivity(struct iwl_priv *priv)` resets sensitivity state and sends the initial firmware sensitivity table.
- `iwl_reset_run_time_calib(struct iwl_priv *priv)` clears runtime calibration state and requests fresh firmware statistics.

No local structs are defined here. The APIs operate on `struct iwl_priv`, whose calibration-related fields are defined outside this listed file.

## Control Flow

This header participates in control flow by making calibration routines callable from association, statistics notification, firmware alive, reset, and debug/control paths elsewhere in the DVM driver.

Expected sequence:

1. Runtime calibration state is reset with `iwl_reset_run_time_calib()`.
2. Sensitivity defaults are initialized with `iwl_init_sensitivity()`.
3. As firmware statistics arrive after association, callers invoke `iwl_sensitivity_calibration()` and `iwl_chain_noise_calibration()`.
4. The implementations decide internally whether enough data exists and whether calibration is disabled.

## Dependencies

`calib.h` includes:

- `dev.h` for `struct iwl_priv` and driver-private state.
- `commands.h` for firmware command structures, table indexes, masks, and calibration constants used by the implementation and by callers that prepare calibration command data.

The header guard is `__iwl_calib_h__`.

## Integration Points

- Integrated by source files that need to trigger runtime calibration, especially after firmware startup, association, or statistics notifications.
- Connects to `calib.c`, which provides all declarations in this header.
- Connects to `agn.h`, which separately declares init calibration result APIs implemented in `calib.c`; together, `agn.h` and `calib.h` expose the calibration surface.
- Connects to firmware command ABI through `commands.h` because sensitivity and chain-noise calibration ultimately produce firmware commands.

## Risks

- Since this header exposes only broad routines, callers must know the correct lifecycle ordering. Calling calibration before `struct iwl_priv` fields are initialized would leave validation to `calib.c`.
- Any signature change must be reflected in all DVM call sites and in `calib.c`.
- Including both `dev.h` and `commands.h` can make this header relatively expensive to include and tightly couples runtime calibration to the firmware ABI.

## Test/Build Signals

- A successful DVM build verifies that the four declarations match `calib.c` definitions and all call sites.
- Configurations that include or exclude runtime calibration functionality should still compile because this header has no conditional declarations.
- Runtime signals are indirect: successful sensitivity initialization, statistics-driven sensitivity updates, chain-noise completion, and reset-triggered statistics requests validate that callers and implementations agree on this API.
