# Research: sources/linux/drivers/media/rc/rc-main.c

## Purpose
This is the central rc-core implementation. It manages RC keymaps, input devices, scancode-to-keycode translation, keydown/repeat/keyup state, sysfs protocol/filter controls, rc device allocation/registration, LIRC registration ordering, raw IR registration, and module initialization for the `/sys/class/rc` class.

## Important APIs/data structures
Key exported APIs include `rc_map_get`, `rc_map_register`, `rc_map_unregister`, `rc_g_keycode_from_table`, `rc_keyup`, `rc_repeat`, `rc_keydown`, `rc_keydown_notimeout`, `rc_allocate_device`, `rc_free_device`, `devm_rc_allocate_device`, `rc_register_device`, `devm_rc_register_device`, and `rc_unregister_device`.

Core state includes the global keymap list protected by `rc_map_lock`, `rc_ida` for minors, the `rc_class`, the feedback LED trigger, per-device input timers, and sysfs attribute groups for protocols, filters, and wakeup filters.

## Control flow
Keymap registration stores map lists globally. When a device is prepared for RX, rc-core loads protocol modules if needed, creates an input key table, sets input capabilities, and wires open/close callbacks. Scancode input flows through `rc_keydown`, `rc_repeat`, and timer callbacks to emit input events and LIRC scancode events.

Device registration validates fields, assigns IDs, prepares raw state for raw devices, registers the class device, registers LIRC before input where needed, sets up the input device, then starts raw decoding. Unregistration reverses that order: raw thread, timers, input device, LIRC, class device.

Sysfs `protocols` writes parse add/remove/set operations, request decoder modules, and call `change_protocol`. Filter sysfs paths validate masks and delegate to driver callbacks when hardware supports filters.

## Dependencies
This file depends on the Linux input subsystem, device class APIs, IDA allocation, timers, sysfs attributes, module autoloading, LED triggers, rc-map definitions, LIRC internals, and raw IR internals from `rc-core-priv.h`.

## Integration points
Every listed RC hardware driver integrates here through `rc_allocate_device`/`rc_register_device`, rc callbacks, protocol masks, map names, and `rc_keydown` or raw event APIs. Raw decoders and LIRC depend on the registration sequencing in this file. Userspace integrates through input devices, `/dev/lirc*` when enabled, and sysfs protocol/filter attributes.

## Risks
Registration order is subtle because LIRC can report keycodes and raw decoding needs per-device threads. Keymap resizing and sysfs protocol writes require careful locking. Protocol autoloading changes available decoders asynchronously. Timer-based keyup/repeat behavior is protocol-dependent, so regressions can appear as stuck keys, missing repeats, or duplicate input events.

## Test/build signals
The module initializes with `rc_core_init`, registering the class, LIRC support, LED trigger, empty map, and CEC map. Strong tests include keymap set/get, scancode lookup, device register/unregister error unwinds, raw and scancode device types, sysfs protocol changes, hardware filter validation, wakeup filters, repeat timers, and builds with LIRC enabled and disabled.
