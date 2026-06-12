# Research: sources/linux/drivers/staging/greybus/audio_manager.c

## Purpose
`audio_manager.c` maintains a kernel-visible registry of connected Greybus audio modules. It owns module IDs, a global module list, the manager kset, and public add/remove/dump APIs used by the audio module driver.

## Important APIs/data structures
- Global `manager_kset`, `modules_list`, `modules_rwsem`, and `module_id` IDA.
- Exports `gb_audio_manager_add()`, `gb_audio_manager_remove()`, `gb_audio_manager_remove_all()`, `gb_audio_manager_put_module()`, `gb_audio_manager_dump_module()`, and `gb_audio_manager_dump_all()`.
- Uses `struct gb_audio_manager_module` and descriptor types from `audio_manager.h`.

## Control flow
Module init creates `/sys/kernel/gb_audio_manager` as a kset and optionally initializes manager sysfs controls. `gb_audio_manager_add()` allocates an ID, creates a module kobject through `audio_manager_module.c`, and appends it under a write semaphore. Remove paths delete from the list, put the kobject, and free the ID. Module exit removes all modules, unregisters the kset, and destroys the IDA.

## Dependencies
Depends on ksets/kobjects, lists, rwsems, IDA allocation, module init/exit, and private module creation/dump helpers. Optional debug sysfs depends on `GB_AUDIO_MANAGER_SYSFS` being defined at build time.

## Integration points
`audio_module.c` registers a manager entry after successful Greybus audio module setup and removes it on disconnect. `audio_manager_module.c` implements per-module kobject creation and default attributes. Optional `audio_manager_sysfs.c` can drive add/remove/dump manually.

## Risks
`gb_audio_manager_dump_module()` drops the read lock before dumping the module pointer, allowing a concurrent remove to free it. `gb_audio_manager_remove_all()` computes `is_empty` after deleting all list entries, so the warning path appears unreachable. Manager entries depend on callers removing IDs during disconnect to avoid stale sysfs nodes.

## Test/build signals
Runtime signals include `/sys/kernel/gb_audio_manager`, per-module kobjects, add/remove uevents, and manager dump logs. Build signals include exports resolved by `gb-audio-module.o` and optional sysfs helper references only when enabled.
