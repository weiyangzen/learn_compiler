# Research: sources/linux/arch/sh/include/asm/setup.h

## Purpose
Collects early boot parameter declarations, machine setup hooks, and memory command-line interfaces for SH.

## Important APIs/Data Structures
- Primary callable routines include `sh_mv_setup`, `check_for_initrd`, `per_cpu_trap_init`, `sh_fdt_init`.
- Important macros and constants include `_SH_SETUP_H`, `PARAM`, `MOUNT_ROOT_RDONLY`, `RAMDISK_FLAGS`, `ORIG_ROOT_DEV`, `LOADER_TYPE`, `INITRD_START`, `INITRD_SIZE`, ....
- Direct include dependencies visible in the file are `<uapi/asm/setup.h>`.

## Control Flow
- The file's executable flow is concentrated in `sh_mv_setup`, `check_for_initrd`, `per_cpu_trap_init`, `sh_fdt_init`, which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<uapi/asm/setup.h>`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Because this file lives in architecture-local low-level code, many regressions only appear on SH hardware or emulation rather than in host-side tests.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `sh_mv_setup`, `check_for_initrd`, `per_cpu_trap_init`, `sh_fdt_init`.
- File shape signal: this header is 27 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
