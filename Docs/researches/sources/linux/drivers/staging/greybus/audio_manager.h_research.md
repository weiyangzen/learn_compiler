# Research: sources/linux/drivers/staging/greybus/audio_manager.h

## Purpose
`audio_manager.h` defines the public data structures and API for the Greybus audio manager registry. It is shared by manager implementation, module kobject creation, optional sysfs controls, and the audio module probe path.

## Important APIs/data structures
- Defines `GB_AUDIO_MANAGER_NAME`, module-name length constants, and sscanf length macro.
- `struct gb_audio_manager_module_descriptor` carries module name, VID, PID, interface ID, input devices, and output devices.
- `struct gb_audio_manager_module` embeds a `kobject`, list node, ID, and descriptor.
- Declares add/remove/remove-all, put, and dump APIs.

## Control flow
Callers fill a descriptor and call `gb_audio_manager_add()` to get an ID. Later they call `gb_audio_manager_remove(id)` to drop the kobject and free the ID. Dump helpers expose module state through kernel logs.

## Dependencies
Depends on kobject and list kernel headers. It is independent of ALSA structures so manager users do not need codec internals.

## Integration points
`audio_module.c` uses this API to publish discovered audio modules. `audio_manager.c`, `audio_manager_module.c`, and `audio_manager_sysfs.c` use the same descriptor formatting and module structure.

## Risks
The API exposes integer IDs without an explicit get-by-ID reference API, so lifetime-safe inspection depends on manager internals. The descriptor uses fixed-size strings and plain integers; callers must truncate or validate names before add.

## Test/build signals
Build signals are shared prototype consistency across manager files and audio module. Runtime signals are created manager entries with the descriptor fields visible as sysfs attributes.
