# Research: sources/linux/drivers/cpuidle/cpuidle-haltpoll.c

## Purpose
This driver implements the cpuidle side of the haltpoll virtualization optimization. It registers a driver whose governor is explicitly `haltpoll`, provides a poll state plus a default architecture idle state, and manages per-CPU devices dynamically as CPUs come online and offline.

## Important APIs/Data Structures
- `haltpoll_driver` is a fixed two-state `cpuidle_driver` whose governor is pinned to `haltpoll`.
- `haltpoll_cpuidle_devices` is a per-CPU allocation of `cpuidle_device` objects.
- `haltpoll_cpu_online()` and `haltpoll_cpu_offline()` register/unregister per-CPU devices and call `arch_haltpoll_enable()` / `arch_haltpoll_disable()`.
- `haltpoll_want()` checks KVM hints or the `force` module parameter to decide whether the driver should load.

## Control Flow
- `haltpoll_init()` rejects explicit `idle=` overrides, verifies KVM paravirt support, initializes the poll state, registers the driver, allocates per-CPU devices, and installs a dynamic CPU hotplug state.
- Each CPU online event registers the device and enables arch haltpoll support.
- Exit removes the hotplug state, unregisters the driver, and frees per-CPU storage.

## Dependencies
- KVM guest paravirtualization support.
- Generic cpuidle framework and `cpuidle_poll_state_init()`.
- Architecture-specific haltpoll enable/disable hooks.

## Integration Points
- Enabled by `CONFIG_HALTPOLL_CPUIDLE`.
- Intended specifically for the haltpoll governor and real-time-oriented guest setups.
- Relies on CPU hotplug callbacks instead of a single static cpuidle registration.

## Risks
- The driver is intentionally specialized; loading it on unsuitable guests can distort idle behavior.
- Correctness depends on matching the cpuidle driver with the haltpoll governor and arch hooks.
- Dynamic per-CPU registration means hotplug failures immediately affect availability on specific CPUs.

## Test/Build Signals
- Positive signals are successful KVM hint detection, driver registration, and per-CPU online registration.
- Negative signals include rejection when `idle=` overrides are present or KVM does not advertise the expected hints.
