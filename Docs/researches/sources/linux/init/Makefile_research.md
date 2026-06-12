# Research: sources/linux/init/Makefile

## Purpose
`init/Makefile` controls compilation of the kernel init objects, mount/initramfs support, delay calibration, initial task object, and generated UTS version headers.

## Important APIs/data structures
- `obj-y` always includes `main.o`, `version.o`, `mounts.o`, and `init_task.o`.
- Conditional objects include `noinitramfs.o`, `initramfs.o`, `calibrate.o`, and `initramfs_test.o`.
- `mounts-y` groups `do_mounts.o`, optionally `do_mounts_rd.o` and `do_mounts_initrd.o`.
- `filechk_uts_version` generates `#define UTS_VERSION "..."`
- `include/generated/utsversion.h` and `$(obj)/utsversion-tmp.h` are generated version inputs.

## Control flow
Kbuild evaluates config symbols, builds the `mounts.o` composite, and generates temporary/final UTS version headers. `version.o` is compiled with the temporary header, while `version-timestamp.o` uses the generated final header.

## Dependencies
The Makefile depends on Kbuild variables and macros such as `obj-y`, `obj-*`, `FORCE`, `filechk`, `KBUILD_BUILD_VERSION`, `KBUILD_BUILD_TIMESTAMP`, and `scripts/build-version`.

## Integration points
It connects `init/Kconfig` selections to compiled init code. It also feeds kernel version strings used by `init/version.c` and timestamp-specific builds.

## Risks
UTS version is limited to 64 characters by the generation command. Config changes can alter whether initramfs or legacy initrd loading code is present. Disabling function/data sections for this directory affects linker garbage-collection expectations.

## Test/build signals
Signals include generated `utsversion-tmp.h` and `include/generated/utsversion.h`, successful composite build of `mounts.o`, and object inclusion matching `CONFIG_BLK_DEV_INITRD`, `CONFIG_BLK_DEV_RAM`, and `CONFIG_GENERIC_CALIBRATE_DELAY`.
