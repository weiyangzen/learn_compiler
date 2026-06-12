# Research: sources/linux/include/linux/devfreq_cooling.h

## Purpose
`devfreq_cooling.h` declares thermal cooling-device integration for devfreq-managed devices.

## Important APIs/data structures
`struct devfreq_cooling_power` optionally supplies `get_real_power()` to provide measured or driver-estimated power for a given devfreq, frequency, and voltage. Enabled APIs include OF-based registration with or without power ops, plain `devfreq_cooling_register()`, energy-model registration through `devfreq_cooling_em_register()`, and unregister.

## Control flow
A devfreq device registers as a thermal cooling device. The thermal framework constrains cooling states, while devfreq cooling translates those states into frequency/power limits. If provided, `get_real_power()` refines power reporting; otherwise framework tables and utilization are used.

## Dependencies
The header depends on `linux/devfreq.h`, `linux/thermal.h`, device tree nodes, and `CONFIG_DEVFREQ_THERMAL`. Disabled builds return `ERR_PTR(-EINVAL)` and no-op unregister.

## Integration points
It bridges devfreq devices, thermal governors, optional power models, device tree cooling bindings, and energy model registration.

## Risks
`get_real_power()` must not report power above the table maximum for the current state. Disabled stubs require callers to handle `ERR_PTR`. Incorrect cooling registration can leave thermal policy unable to throttle a hot device.

## Test/build signals
Build signals include thermal devfreq enabled and disabled configurations. Runtime signals include cooling-device registration, thermal governor state changes limiting devfreq, power reporting, and unregister cleanup.
