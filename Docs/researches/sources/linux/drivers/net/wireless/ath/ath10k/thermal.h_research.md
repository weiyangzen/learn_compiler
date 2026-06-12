# Research: sources/linux/drivers/net/wireless/ath/ath10k/thermal.h

## Purpose
Defines ath10k thermal state, constants, and public thermal hooks, with inline stubs when Linux thermal support is not reachable.

## Important APIs/Data Structures
Constants define default/min quiet periods, quiet start offset, hwmon name length, sync timeout, and max throttle percentage. `struct ath10k_thermal` stores the cooling device, WMI completion, throttle state, quiet period, and last temperature.

## Control Flow
Preprocessor flow selects real declarations under `IS_REACHABLE(CONFIG_THERMAL)` and no-op stubs otherwise. Runtime control flow lives in `thermal.c`.

## Dependencies
Uses Linux thermal cooling device and completion types through surrounding ath10k/kernel includes. State comments define locking: throttle and quiet period under `conf_mutex`, temperature under `data_lock`.

## Integration Points
The `struct ath10k` core embeds this state and calls registration/unregistration during device lifecycle. WMI events and configuration paths use the declared hooks without scattering thermal ifdefs.

## Risks
Locking rules must be followed by all users to avoid races between WMI events, sysfs reads, and thermal framework callbacks. Disabled stubs make thermal absence look like successful registration, so runtime feature checks must rely on configuration/service availability.

## Test/Build Signals
Compile with thermal enabled and disabled. Runtime signals include correct throttle bounds, WMI completion handling, and stable behavior when firmware lacks thermal service.
