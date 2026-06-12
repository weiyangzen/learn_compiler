# Research: sources/linux/include/linux/pwrseq/provider.h

## Purpose
Declares the provider-side generic power sequencing API for registering sequencers, units, dependencies, and targets.

## Important APIs/Data Structures
Key types are `pwrseq_power_state_func`, `pwrseq_match_func`, `struct pwrseq_unit_data`, `struct pwrseq_target_data`, and `struct pwrseq_config`. APIs include `pwrseq_device_register()`, `pwrseq_device_unregister()`, `devm_pwrseq_device_register()`, and `pwrseq_device_get_drvdata()`.

## Control Flow
Providers describe units with dependencies and enable/disable callbacks, group them into named targets, and register a sequencer. Consumer matching is delegated to the provider's `match` callback.

## Dependencies
References device, module, and opaque pwrseq device objects.

## Integration Points
Board-specific or device-specific sequencing providers expose reusable sequencing targets to consumer drivers.

## Risks
Dependency arrays and target arrays must be NULL-terminated. Enable/disable ordering and post-enable callbacks affect shared hardware state.

## Test/Build Signals
Provider registration tests, dependency order tests, match callback tests, and managed unregister cleanup provide coverage.
