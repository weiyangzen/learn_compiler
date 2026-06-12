# Research: sources/linux/fs/exportfs/Makefile

## Purpose
This Makefile wires the generic filesystem export support code into the Linux build. It builds the `exportfs` object when `CONFIG_EXPORTFS` is enabled and composes that object from `expfs.o`.

## Important APIs/Data Structures
- `obj-$(CONFIG_EXPORTFS) += exportfs.o` adds the module or built-in object according to the Kconfig symbol.
- `exportfs-objs := expfs.o` declares that `exportfs.o` is linked from the implementation unit in `expfs.c`.

## Control Flow
There is no runtime control flow. The kernel build system reads the conditional object assignment, includes `exportfs.o` only when export support is selected, and links `expfs.o` into that composite object.

## Dependencies
The only explicit dependency is the build-time `CONFIG_EXPORTFS` symbol. The generated object depends on symbols compiled from `expfs.c` and the kernel exportfs/VFS headers used there.

## Integration Points
This file integrates `fs/exportfs/expfs.c` with kbuild. Other filesystems and NFS/export callers consume the exported symbols from `exportfs.o`; this Makefile determines whether those symbols are present.

## Risks
Because this is a small kbuild file, the main risks are misnaming the composite object, breaking the `CONFIG_EXPORTFS` conditional, or failing to include new implementation objects if exportfs grows. Any of those would produce link failures or missing exportfs functionality.

## Test/Build Signals
- A kernel configuration with `CONFIG_EXPORTFS=y` should compile and link `exportfs.o` built from `expfs.o`.
- A modular configuration should produce the corresponding exportfs module object if the symbol is configured that way.
- A disabled configuration should omit this object and surface missing-symbol build errors in consumers that incorrectly require exportfs without selecting it.
