# Research: sources/linux/fs/kernfs/Makefile

## Purpose
`Makefile` defines the kernfs object files that make up the pseudo filesystem implementation.

## Important APIs/Data Structures
The build rule is `obj-y := mount.o inode.o dir.o file.o symlink.o`. This declares that kernfs is built from mount, inode, directory, file, and symlink implementation units when the directory is selected by the kernel build.

## Control Flow
There is no runtime control flow. Kbuild reads this file and compiles/links the listed object files into the built-in object for the kernfs directory.

## Dependencies
The rule depends on Kbuild infrastructure and on the corresponding C files existing in `sources/linux/fs/kernfs/`. It pairs with `Kconfig`, where `KERNFS` is defined as an internal selectable symbol.

## Integration Points
`dir.o` corresponds to `dir.c` in this work item. Other listed objects provide kernfs mount, inode, file, and symlink functionality that `dir.c` references through shared internal headers and operation tables.

## Risks
Removing or renaming an object here would break kernfs link coverage. Adding conditional objects would require matching Kconfig conditions. Since all objects are in `obj-y`, kernfs is treated as built-in within the selected build context rather than split into optional per-feature pieces here.

## Test/Build Signals
The primary signal is a successful kernel build with `KERNFS` selected and all five object files compiled. Link errors would reveal missing objects or mismatched cross-file symbols.
