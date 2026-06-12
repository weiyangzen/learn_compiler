# Research: sources/linux/fs/vboxsf/Makefile

## Purpose
This Makefile defines how the VirtualBox shared-folder filesystem is built. It creates the composite `vboxsf.o` object when `CONFIG_VBOXSF_FS` is enabled and lists the implementation units that form the module or built-in driver.

## Important APIs/data structures
The key build variables are `obj-$(CONFIG_VBOXSF_FS)` and `vboxsf-y`. `vboxsf-y` includes `dir.o`, `file.o`, `utils.o`, `vboxsf_wrappers.o`, and `super.o`, which together provide VFS operations, shared-folder host calls, inode utilities, and filesystem registration.

## Control flow
During kbuild, `CONFIG_VBOXSF_FS=y` links `vboxsf.o` into the kernel, while `CONFIG_VBOXSF_FS=m` builds it as a loadable module. The composite object is assembled from the listed object files in one driver namespace.

## Dependencies
The Makefile depends on the Kconfig symbol declared in the same directory. It intentionally does not list `shfl_hostintf.h` or `vfsmod.h` because headers are tracked through normal compiler dependency generation.

## Integration points
The object list defines module composition visible to `module_init()` and `module_exit()` in `super.c`. It ensures the global VFS operation tables declared in `vfsmod.h` and defined across `dir.c` and `file.c` are linked with the wrapper functions used by both.

## Risks
Omitting a required object would cause unresolved symbols or missing filesystem behavior. Adding new source files without updating `vboxsf-y` would silently exclude functionality from the built driver. The build file has no conditional object split for optional features, so source files must guard config-specific code internally if future options are added.

## Test/build signals
Compile with `CONFIG_VBOXSF_FS=m` and `CONFIG_VBOXSF_FS=y` to verify composite linking. A module build should produce `vboxsf.ko`; built-in mode should register the `vboxsf` filesystem during kernel initialization when the driver is loaded.
