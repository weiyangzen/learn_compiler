# Research: sources/linux/include/linux/devfreq-governor.h

## Purpose
`devfreq-governor.h` is the internal header for devfreq governors. It declares governor metadata, event IDs, monitor control helpers, governor registration, and frequency-stat update helpers.

## Important APIs/data structures
Constants include `DEVFREQ_NAME_LEN`, governor event IDs, min/max frequency sentinels, feature flags such as immutable and IRQ-driven, and governor sysfs attribute flags. `struct devfreq_governor` contains list linkage, fixed-size name, attribute flags, feature flags, `get_target_freq()`, and `event_handler()`.

APIs include monitor start/stop/suspend/resume, update interval, add/remove/devm-add governor, update status/target, frequency range query, and inline `devfreq_update_stats()`.

## Control flow
A governor registers a `struct devfreq_governor`. Devfreq core starts monitoring, calls governor event handlers under `devfreq->lock`, asks for target frequencies, and updates device frequency and statistics. IRQ-driven governors can opt out of scheduled polling work.

## Dependencies
The header depends on `linux/devfreq.h` for `struct devfreq` and device profile data.

## Integration points
It is the policy side of the devfreq framework, integrating governor implementations with the core devfreq object, sysfs attributes, OPP constraints, and transition/stat accounting.

## Risks
The callbacks run with `devfreq->lock` held, so governors must avoid deadlocks and long blocking operations. `devfreq_update_stats()` fails if the device profile lacks `get_dev_status()`. Governor names are fixed-length arrays and must fit `DEVFREQ_NAME_LEN`.

## Test/build signals
Build signal is governor modules compiling against `struct devfreq_governor`. Runtime signals include registration/unregistration, event handler sequencing, target frequency decisions, stats updates, and polling or IRQ-driven monitor behavior.
