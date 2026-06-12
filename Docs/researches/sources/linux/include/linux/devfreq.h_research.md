# Research: sources/linux/include/linux/devfreq.h

## Purpose
`devfreq.h` declares the Dynamic Voltage and Frequency Scaling framework for non-CPU devices. It defines device profiles, runtime state, transition notifications, statistics, OPP integration, passive/simple governor data, and public registration APIs.

## Important APIs/data structures
`struct devfreq_dev_status` carries total/busy time and current frequency. `struct devfreq_dev_profile` is supplied by a device driver and contains initial frequency, polling interval, timer type, target/get-status/get-current callbacks, exit callback, frequency table, cooling flag, and sysfs groups. `struct devfreq` is the core object with device, profile, governor, OPP table, notifier block, delayed work, frequency table, previous frequency, last status, governor data, PM QoS requests, suspend/resume state, stats, notifier head, thermal cooling pointer, and PM QoS notifier blocks.

Public APIs include add/remove/devm add/remove, suspend/resume helpers, global suspend/resume, `update_devfreq()`, OPP notifier helpers, transition notifier helpers, phandle/node lookup, and disabled-build stubs. Data structures for `simple_ondemand` and `passive` governors are also defined.

## Control flow
A device driver registers a devfreq device with a profile and governor name. The core polls or receives events, obtains status, asks the governor for a target, calls the profile `target()` callback, updates transition stats, and notifies listeners. PM callbacks suspend/resume monitoring and frequency state.

## Dependencies
The header depends on the device model, notifier chains, OPP, PM QoS, delayed work, SRCU notifier heads, and thermal cooling forward declarations. It is gated by `CONFIG_PM_DEVFREQ`.

## Integration points
It integrates device drivers with governors, OPP tables, PM QoS min/max constraints, device tree phandles, thermal cooling, and transition notifiers. Passive data links a child device to a parent devfreq or cpufreq source.

## Risks
Profile callbacks must update `freq` correctly and report status in a governor-compatible way. Frequency tables must be sorted ascending. Disabled stubs can return success for unregister paths and errors for add/lookup paths, so callers must handle absent devfreq support. Locking rules require governors to protect shared access with `devfreq->lock` outside core callbacks.

## Test/build signals
Build signals include `CONFIG_PM_DEVFREQ` enabled and disabled. Runtime signals include device registration, polling and non-polling governors, OPP notifier reactions, PM QoS constraint changes, suspend/resume, transition notifier delivery, stats accounting, and passive governor parent updates.
