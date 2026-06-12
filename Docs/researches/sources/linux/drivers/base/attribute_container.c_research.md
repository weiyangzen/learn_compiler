# Research: sources/linux/drivers/base/attribute_container.c

## Purpose
Implements the attribute-container mechanism, which lets independent class-like containers dynamically attach class devices and sysfs attributes to matching generic devices without bloating every `struct device`.

## Important APIs/data structures
- `struct internal_container`: private binding between an `attribute_container`, its `classdev`, and klist membership.
- Global registries `attribute_container_list` and `attribute_container_mutex`.
- Core APIs: `attribute_container_register()`, `unregister()`, `add_device()`, `remove_device()`, `device_trigger()`, `device_trigger_safe()`, `add_attrs()`, `add_class_device()`, `remove_attrs()`, and `find_class_device()`.
- `klist` infrastructure tracks per-container class devices with reference-managed iteration.

## Control flow
- Containers register themselves globally with initialized klist state.
- When a generic device appears, `attribute_container_add_device()` iterates registered containers, calls each match function, allocates an `internal_container`, initializes a class device parented by the generic device, and either triggers custom creation logic or directly adds the class device plus attrs.
- Removal walks the same matching containers, unlinks the `internal_container`, and either calls custom removal logic or removes attrs/unregisters the class device.
- The “safe trigger” path executes an operation across all matching classdevs and, on failure, optionally undoes prior work to provide all-or-nothing semantics.

## Dependencies
- Device core, klist, sysfs, class infrastructure, mutexes, and list management.
- Tied to internal driver-core declarations in `base.h`.

## Integration points
- Used by subsystems that want to layer per-device sysfs/class behavior onto existing devices dynamically.
- Bridges generic devices to classes without forcing permanent storage in every device instance.

## Risks
- The file has explicit iterator caveats around `klist_for_each_entry` and early break behavior; misuse is already documented in comments.
- Matching/removal logic depends on container-provided callbacks remaining consistent over time.
- The class release callback is set through the container’s class object, so incorrect sharing assumptions could affect unrelated users of that class.

## Test/build signals
- `attribute_container_unregister()` returning `-EBUSY` when live class devices remain is a key runtime correctness check.
- Exported GPL symbols indicate this is intended as reusable driver-core infrastructure rather than private helper code.
