# Research: sources/linux/drivers/regulator/dummy.c

## Purpose

`dummy.c` creates the global dummy regulator used when systems need a placeholder always-on regulator, including testing environments and mixed controllable/non-controllable regulator setups.

## Important APIs and Data Structures

- `dummy_regulator_rdev` is the exported global pointer to the registered dummy `regulator_dev`.
- `dummy_initdata` marks the regulator constraints as `always_on`.
- `dummy_ops` is an empty regulator operation table.
- `dummy_desc` describes a voltage regulator named `regulator-dummy` with ID `-1`.
- `dummy_regulator_probe()` registers the dummy regulator on a faux device.
- `regulator_dummy_init()` creates the faux device named `reg-dummy`.

## Control Flow

Initialization calls `faux_device_create()` with `dummy_regulator_driver`. The faux-device probe registers `dummy_desc` with the always-on init data and stores the resulting `rdev` globally. Errors are logged and abort registration.

## Dependencies

- Faux device core from `linux/device/faux.h`.
- Regulator provider APIs and machine constraints.
- Private declaration in `dummy.h`.

## Integration Points

- Used by regulator core initialization paths that need a singleton dummy supply.
- Exposes `dummy_regulator_rdev` to other regulator code through `dummy.h`.
- The dummy regulator has no hardware operations and relies on constraints/core behavior.

## Risks

- Global `dummy_regulator_rdev` is mutable and assumes singleton initialization.
- Empty ops mean most hardware-specific operations are unavailable or handled generically as unsupported.
- `regulator_dummy_init()` only logs faux-device allocation failure; callers do not receive an error.

## Test and Build Signals

- Build with faux device and regulator provider support.
- Initialization tests should verify `regulator_dummy_init()` creates one `regulator-dummy` rdev marked always-on.
- Consumer tests should confirm dummy fallback behavior does not advertise unsupported voltage/current controls.
