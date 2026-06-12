# Research: sources/linux/drivers/base/soc.c

## Purpose

`soc.c` implements the generic SoC identification bus in the device core. It lets platform code register a synthetic `soc` device with machine/family/revision/serial metadata, exposes that metadata through sysfs, and provides a matching helper for drivers or platform code that need to branch on SoC identity outside device tree matching.

## Important APIs/Data Structures

- `struct soc_device` wraps an embedded `struct device`, a pointer to `struct soc_device_attribute`, and an allocated numeric ID.
- The static `soc_bus_type` defines the synthetic `soc` bus used for registration and matching.
- Exported APIs are `soc_device_to_device()`, `soc_attr_read_machine()`, `soc_device_register()`, `soc_device_unregister()`, and `soc_device_match()`.
- Sysfs attributes are `machine`, `family`, `serial_number`, `soc_id`, and `revision`, all served through `soc_info_show()`.
- `soc_ida` allocates unique `socN` names and reclaims them in `soc_release()`.

## Control Flow

- Early platform code may call `soc_device_register()` before the bus is registered. In that case the file saves the attributes in `early_soc_dev_attr` and defers actual device creation.
- `soc_bus_register()` runs at `core_initcall` time, registers the `soc` bus, marks it ready, and if early attributes were cached it immediately replays `soc_device_register()`.
- A normal registration allocates `struct soc_device`, allocates the attribute-group array, assigns a reclaimable ID via `ida_alloc()`, binds the `soc` bus, sets the release callback, names the device `soc%d`, and calls `device_register()`.
- Sysfs visibility is filtered by `soc_attribute_mode()`, so empty metadata fields simply disappear instead of showing empty files.
- `soc_device_match()` walks a zero-terminated array of `struct soc_device_attribute` match templates. For each template it either scans registered `soc` devices via `bus_for_each_dev()` or, if only early data exists, compares against `early_soc_dev_attr`.

## Dependencies

- Uses the device core, sysfs, IDA allocator, and `glob_match()` pattern matching.
- Uses OF helper `of_machine_read_model()` to populate the machine field when the caller left it empty.
- Exposes attributes through the generic driver-core bus/device infrastructure.

## Integration Points

- Platform/arch code registers SoC identity through `soc_device_register()`.
- Drivers or generic platform code can call `soc_device_match()` with wildcard patterns, using the `.data` field in the match table to carry per-match configuration.
- The file bridges device-tree-derived machine strings into a generic `soc` device for userspace visibility.

## Risks

- The early-registration path is intentionally stateful and only supports one deferred registration; a second early caller receives `-EBUSY`.
- Matching uses glob patterns, not exact comparisons, so overly broad patterns may select the wrong SoC entry.
- `soc_device_match()` depends on either a registered bus device or `early_soc_dev_attr`; the behavior before bus registration is limited and somewhat special-cased.

## Test/Build Signals

- Build signals are the exported symbols and `core_initcall(soc_bus_register)`.
- Sysfs attribute gating and pattern matching are the main behavioral contracts to validate.
- No dedicated tests from the listed files target `soc.c`; validation is mainly by successful registration, correct sysfs output, and correct `soc_device_match()` results at runtime.
