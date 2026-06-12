# Research: sources/linux/drivers/staging/greybus/audio_manager_sysfs.c

## Purpose
`audio_manager_sysfs.c` implements optional debug sysfs controls for manually adding, removing, and dumping Greybus audio manager module entries.

## Important APIs/data structures
- Provides `gb_audio_manager_sysfs_init()`.
- Defines manager-level kobject attributes `add`, `remove`, and `dump`, all write-only via store callbacks.
- Parses `struct gb_audio_manager_module_descriptor` fields using the public name-length macros.

## Control flow
Init creates the three sysfs files on the manager kobject. Writing a formatted descriptor to `add` calls `gb_audio_manager_add()`. Writing an integer ID to `remove` calls `gb_audio_manager_remove()`. Writing an ID or `all` to `dump` calls the corresponding dump API.

## Dependencies
Depends on sysfs/kobject APIs, string parsing, and audio manager public/private headers. The `Makefile` currently leaves this file out unless commented debug build logic is restored.

## Integration points
When enabled, it attaches to `/sys/kernel/gb_audio_manager` created by `audio_manager.c`. It is intended for debugging manager behavior independently of real Greybus audio module hotplug.

## Risks
The `kstrtoint()` return handling checks for `num != 1`, but `kstrtoint()` returns `0` on success, making `remove` and numeric `dump` reject valid integer input. The add parser requires an exact seven-field format with spaces in field names, making it brittle. The feature is not built by default, so it may drift from current APIs.

## Test/build signals
Build signal requires enabling `GB_AUDIO_MANAGER_SYSFS` and including this object. Runtime signals are the presence of manager `add`, `remove`, and `dump` files and successful manual module kobject creation/removal.
