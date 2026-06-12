# Research: sources/linux/drivers/staging/greybus/audio_manager_module.c

## Purpose
`audio_manager_module.c` implements per-module kobject creation for Greybus audio manager entries. It defines sysfs attributes for module metadata and sends add uevents with descriptor fields.

## Important APIs/data structures
- `struct gb_audio_manager_module_attribute` wraps a sysfs attribute with show/store callbacks.
- `gb_audio_module_type` provides sysfs ops, release callback, and default attribute groups.
- Exports `gb_audio_manager_module_create()` and `gb_audio_manager_module_dump()`.
- Default attributes expose `name`, `vid`, `pid`, `intf_id`, `ip_devices`, and `op_devices`.

## Control flow
Creation allocates a `gb_audio_manager_module`, initializes list/kobject state, copies the descriptor, sets the manager kset, calls `kobject_init_and_add()` with the numeric ID as name, emits a `KOBJ_ADD` uevent with descriptor environment variables, and returns the module pointer. Release frees the module on final kobject put.

## Dependencies
Depends on kobjects, sysfs attribute groups, allocation, and `audio_manager_private.h`. It is called by `audio_manager.c` under ID management.

## Integration points
Manager add/remove operations create and put these kobjects. Userspace can observe metadata attributes and add uevents under the manager kset.

## Risks
Allocation uses `GFP_ATOMIC` even though manager add is not obviously atomic context, which can reduce allocation reliability. Sysfs show methods omit trailing newlines, which is less conventional for sysfs. Uevent environment names include slashes and spaces (`I/P DEVICES`, `O/P DEVICES`), which may be awkward for userspace parsers.

## Test/build signals
Runtime signals include kobjects named by numeric ID, metadata files under each kobject, add uevents, and dump logs. Build signals include manager linkage against create/dump symbols.
