# Research: sources/linux/drivers/video/backlight/backlight.c

## Purpose
This file implements the Linux backlight class core. It registers `/sys/class/backlight`, provides standard sysfs attributes, manages backlight device lifetime, emits userspace notifications, handles display blanking interactions, and exports registration/lookup helpers for hardware drivers.

## Important APIs and Data Structures
Global state is `backlight_dev_list` protected by `backlight_dev_list_mutex`. Important exported APIs include `backlight_notify_blank`, `backlight_notify_blank_all`, `backlight_device_set_brightness`, `backlight_force_update`, `backlight_device_register`, `backlight_device_unregister`, `devm_backlight_device_register`, `devm_backlight_device_unregister`, `backlight_device_get_by_type`, `backlight_device_get_by_name`, `of_find_backlight_by_node`, and `devm_of_find_backlight`. Sysfs attributes are `bl_power`, `brightness`, `actual_brightness`, `max_brightness`, `scale`, and `type`.

## Control Flow
Class init registers `backlight_class` at `postcore_initcall` and initializes the global list. Driver registration allocates a `struct backlight_device`, initializes locks, copies properties, registers the device, stores ops, and adds it to the global list. Sysfs writes take `ops_lock`, validate values, update properties, call `backlight_update_status`, and emit uevents. `actual_brightness` calls driver `get_brightness` when available. Display blank notifications maintain `use_count` and set or clear `BL_CORE_FBBLANK` before calling driver updates. PM suspend/resume sets `BL_CORE_SUSPENDED` for drivers that opt into `BL_CORE_SUSPENDRESUME`.

## Dependencies
The file depends on the device class core, sysfs, kobject uevents, notifier-style update reasons, OF lookup helpers, devres, mutexes, and optionally PMAC backlight compatibility.

## Integration Points
Every driver in this directory registers through this core. Display drivers call blank notification helpers. Device-tree display drivers can find associated backlights through the `backlight` phandle and devm lookup API.

## Risks
Callers of non-devm lookup APIs must manage device references correctly. `backlight_device_set_brightness` emits an event even on error after attempting the update. The global list is protected, but `backlight_device_get_by_type` returns a pointer without taking a device reference. Driver ops are nulled on unregister to protect sysfs races.

## Test and Build Signals
Signals include class creation before driver registration, sysfs ABI correctness, uevent `SOURCE=` values for sysfs/hotkey/unknown, blanking use-count transitions, suspend/resume state bits, devm unregister release, OF lookup returning `-EPROBE_DEFER` when a phandle target is not ready, and module exit class cleanup.
