# Research: sources/linux/arch/sh/include/asm/platform_early.h

## Purpose
Declares early platform setup hooks invoked before the full machine vector and device model are available.

## Important APIs/Data Structures
- Primary callable routines include `sh_early_platform_add_devices`, `sh_early_platform_driver_register_all`, `sh_early_platform_driver_register`, `is_sh_early_platform_device`, `sh_early_platform_driver_probe`.
- Key data structures or typed layouts include `struct sh_early_platform_driver`.
- Important macros and constants include `__PLATFORM_EARLY__`, `EARLY_PLATFORM_ID_UNSET`, `EARLY_PLATFORM_ID_ERROR`, `sh_early_platform_init(class_string, platdrv)`, `sh_early_platform_init_buffer(class_string, platdrv, buf, bufsiz)`.
- Direct include dependencies visible in the file are `<linux/types.h>`, `<linux/platform_device.h>`, `<linux/pm_runtime.h>`, `<linux/slab.h>`.

## Control Flow
- The file's executable flow is concentrated in `sh_early_platform_add_devices`, `sh_early_platform_driver_register_all`, `sh_early_platform_driver_register`, `is_sh_early_platform_device`, `sh_early_platform_driver_probe`, which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<linux/types.h>`, `<linux/platform_device.h>`, `<linux/pm_runtime.h>`, `<linux/slab.h>`.
- Cross-file linkage is visible through extern declarations like `sh_early_platform_driver_register`, `sh_early_platform_add_devices`, `sh_early_platform_driver_register_all`, `sh_early_platform_driver_probe`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `sh_early_platform_add_devices`, `sh_early_platform_driver_register_all`, `sh_early_platform_driver_register`, `is_sh_early_platform_device`, `sh_early_platform_driver_probe`.
- File shape signal: this header is 61 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
