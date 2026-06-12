# Research: sources/linux/drivers/devfreq/devfreq.c

## Purpose
`devfreq.c` is the central DVFS framework for non-CPU devices. It owns the `struct devfreq` lifecycle, governor registration and switching, polling helpers, transition statistics, QoS/OPP constraint handling, sysfs/debugfs exposure, and notifier plumbing used by bus, memory, and uncore frequency drivers.

## Important APIs/data structures
- Global registries:
  - `devfreq_governor_list`
  - `devfreq_list`
  - `devfreq_class`
  - `devfreq_wq`
- Core structures manipulated here:
  - `struct devfreq`
  - `struct devfreq_governor`
  - `struct devfreq_dev_profile`
  - `struct devfreq_freqs`
- Key exported APIs:
  - device lifecycle: `devfreq_add_device()`, `devfreq_remove_device()`, `devm_devfreq_add_device()`
  - governor lifecycle: `devfreq_add_governor()`, `devfreq_remove_governor()`, `devm_devfreq_add_governor()`
  - update path: `update_devfreq()`, `devfreq_update_target()`, `devfreq_update_status()`
  - monitoring helpers: `devfreq_monitor_start/stop/suspend/resume()`, `devfreq_update_interval()`
  - topology lookup: `devfreq_get_devfreq_by_node()`, `devfreq_get_devfreq_by_phandle()`
  - OPP helpers: `devfreq_recommended_opp()`, OPP notifier registration helpers
  - transition notifier registration helpers
- State tracked per device:
  - governor pointer, frequency table, stats tables, PM QoS requests, suspend/resume frequencies, notifier blocks, and polling work item.

## Control flow
- `devfreq_init()` creates the `devfreq` class, a freezable workqueue, and `debugfs/devfreq/devfreq_summary`.
- `devfreq_add_device()` validates input, derives or adopts a frequency table, reads initial OPP/QoS constraints, registers the class device, allocates transition statistics, installs QoS requests/notifiers, resolves the governor, starts it through `event_handler(DEVFREQ_GOV_START)`, updates governor-specific sysfs, and links the instance into `devfreq_list`.
- Frequency changes follow:
  - governor `get_target_freq()`
  - `devfreq_get_freq_range()` constraint clamping
  - `devfreq_set_target()` with pre/post transition notifier calls, device `target()` callback, tracepoint emission, stats update, and `previous_freq` bookkeeping.
- Polling governors reuse `devfreq_monitor()`, which calls `update_devfreq()` and requeues delayed work.
- Sysfs handlers allow governor switching, PM QoS-backed min/max frequency constraints, polling interval/timer changes, and transition-stat resets.
- Suspend/resume paths call governor suspend/resume events and optionally force `suspend_freq` / `resume_freq`.

## Dependencies
- PM OPP, PM QoS, workqueues, SRCU notifiers, debugfs, sysfs, DT, tracepoints, cooling-device registration.
- Device drivers must supply `struct devfreq_dev_profile`; governors must supply `struct devfreq_governor`.

## Integration points
- All devfreq drivers depend on this file’s registration and target-update contract.
- Passive governor and dependent devices consume transition notifiers from here.
- Userspace interacts through class sysfs attributes and debugfs summary.
- Cooling integration is enabled when `profile->is_cooling_device` is set.

## Risks
- The framework mixes several asynchronous inputs: governors, OPP notifiers, QoS notifiers, sysfs writes, and suspend/resume. Incorrect driver locking can surface as frequency oscillation or deadlocks.
- `devfreq_remove_device()` relies on `device_unregister()` and `devfreq_dev_release()` for full cleanup; drivers that keep stale pointers can use freed objects.
- Governor switching is blocked for immutable governors, but mutable governors still depend on correct stop/start behavior and sysfs group updates.
- Constraint handling assumes a sane OPP table. Missing or inconsistent OPP entries break range derivation and target selection.

## Test/build signals
- `subsys_initcall(devfreq_init)` makes this a core framework component.
- The file exposes many `EXPORT_SYMBOL*` entry points, so successful builds imply ABI consumers exist elsewhere.
- Runtime health signals include populated `/sys/class/devfreq`, working `available_governors`, nonempty transition stats, and a coherent `debugfs/devfreq_summary`.
