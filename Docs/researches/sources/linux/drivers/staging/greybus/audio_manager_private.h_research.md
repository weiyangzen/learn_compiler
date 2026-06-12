# Research: sources/linux/drivers/staging/greybus/audio_manager_private.h

## Purpose
`audio_manager_private.h` declares internal helpers shared among Greybus audio manager implementation files without exposing them through the public manager header.

## Important APIs/data structures
- Declares `gb_audio_manager_module_create()`.
- Declares `gb_audio_manager_module_dump()`.
- Declares optional `gb_audio_manager_sysfs_init()`.
- Includes `audio_manager.h` for module and descriptor structures.

## Control flow
`audio_manager.c` calls module creation/dump helpers and optionally calls sysfs init at manager kset creation. `audio_manager_module.c` and `audio_manager_sysfs.c` provide the implementations.

## Dependencies
Depends on kobject types and public audio manager definitions. Optional sysfs support depends on build flags in the `Makefile`.

## Integration points
This header forms the private link between manager core, per-module kobject support, and optional manual sysfs controls.

## Risks
It declares `gb_audio_manager_sysfs_init()` unconditionally, while the object file is not built by default. Calls are guarded by `GB_AUDIO_MANAGER_SYSFS`, so build flags must remain synchronized.

## Test/build signals
Build success with default flags verifies private module helpers. Enabling `GB_AUDIO_MANAGER_SYSFS` would additionally verify the sysfs init declaration and object inclusion.
