# Research: sources/linux/drivers/devfreq/devfreq-event.c

## Purpose
`devfreq-event.c` is the core framework for devfreq event providers. It exposes a class-based registration API for hardware counters that report load-related measurements, then gives devfreq clients a common way to enable those counters, start a sampling window, read aggregated event data, and tear devices down safely.

## Important APIs/data structures
- `struct devfreq_event_dev`: framework-owned runtime object with `lock`, `enable_count`, embedded `struct device`, and `desc`.
- `struct devfreq_event_desc`: provider-supplied descriptor carrying `name`, `ops`, and opaque `driver_data`.
- `struct devfreq_event_ops`: provider callbacks used here: `enable`, `disable`, `set_event`, `get_event`, `reset`.
- Public APIs:
  - `devfreq_event_enable_edev()` / `devfreq_event_disable_edev()`
  - `devfreq_event_set_event()` / `devfreq_event_get_event()` / `devfreq_event_reset_event()`
  - `devfreq_event_get_edev_by_phandle()` and `devfreq_event_get_edev_count()`
  - `devfreq_event_add_edev()` / `devfreq_event_remove_edev()`
  - managed wrappers `devm_devfreq_event_add_edev()` / `devm_devfreq_event_remove_edev()`
- Global state:
  - `devfreq_event_class`
  - `devfreq_event_list` protected by `devfreq_event_list_lock`

## Control flow
- Initialization runs at `subsys_initcall(devfreq_event_init)`, creates the `devfreq-event` class, and attaches sysfs groups.
- Event providers call `devfreq_event_add_edev()` or the devm variant. The framework validates required callbacks, allocates `struct devfreq_event_dev`, registers a device named `eventN`, and appends it to the global list.
- Consumers typically resolve event devices through DT phandles using `devfreq_event_get_edev_by_phandle()`.
- Runtime use is reference-counted:
  - `enable_edev()` calls provider `enable()` only on the first user.
  - `disable_edev()` decrements the count and calls provider `disable()` on the last user.
- Sampling sequence is split:
  - `set_event()` starts/configures measurement.
  - `get_event()` fetches `load_count` and `total_count`, zeroing the result on failure.
  - `reset_event()` optionally resets provider state.
- Removal deletes the device from the global list and unregisters the class device.

## Dependencies
- Linux device model, class registration, devres, sysfs, DT phandle helpers, list/mutex primitives.
- Provider drivers must implement `struct devfreq_event_ops`.

## Integration points
- Used by SoC event drivers such as Exynos NoC/PPMU and Rockchip DFI.
- Used by devfreq clients such as bus or memory controllers that need bandwidth/utilization feedback.
- Exposes sysfs attributes `name` and `enable_count` per event device.

## Risks
- `enable_count` is purely software-managed; unbalanced enable/disable calls produce warnings and errors.
- `get_edev_by_phandle()` falls back from parent-node matching to descriptor-name matching, which can hide DT/provider naming mismatches.
- Provider callbacks run under `edev->lock`; callback implementations must avoid lock inversions.

## Test/build signals
- Built as part of the devfreq framework and exported through `EXPORT_SYMBOL_GPL`.
- `subsys_initcall()` and class creation indicate it is expected to exist early for provider/consumer probes.
- Presence of sysfs attributes and DT lookup helpers suggests validation signals are successful probe ordering, visible `eventN` devices, and correct phandle resolution at runtime.
