# Research: sources/linux/drivers/md/dm-vdo/Makefile

## Purpose

This Makefile defines how the VDO Device Mapper target is built. It sets include paths, attaches the VDO composite object to `CONFIG_DM_VDO`, and lists all object files that form `dm-vdo.o`.

## Important APIs/Data Structures

- `ccflags-y := -I$(src) -I$(src)/indexer` adds the VDO root and indexer directories to the compiler include search path.
- `obj-$(CONFIG_DM_VDO) += dm-vdo.o` makes the composite object conditional on the Kconfig option.
- `dm-vdo-objs := ...` enumerates the component objects, including administrative state, completions, block map, data VIO, dedupe, target glue, recovery/repair, slab depot, thread utilities, and indexer objects.

## Control Flow

- Kbuild evaluates `CONFIG_DM_VDO`; if enabled as built-in or module, it builds each object listed in `dm-vdo-objs` and links them into the single `dm-vdo.o` composite.
- The include flags let source files include headers from the VDO directory and its `indexer` subdirectory without long relative paths.
- Module naming follows the composite object name, matching the Kconfig help text that says the module is called `dm-vdo`.

## Dependencies

- The `CONFIG_DM_VDO` Kconfig symbol from `dm-vdo/Kconfig`.
- All listed `.c` files and their headers, including both top-level VDO files and `indexer/*` files.
- Kbuild support for composite objects through the `foo-objs` convention.

## Integration Points

- This file integrates the large VDO subsystem into the Linux drivers/md build.
- It includes the files researched here: `action-manager.o` and `admin-state.o`.
- The target glue object `dm-vdo-target.o` is linked with the internal VDO engine, making the composite available as a DM target when configured.

## Risks

- Omitting an object from `dm-vdo-objs` can produce unresolved symbols or silently remove required runtime behavior.
- Stale entries for removed files will break the build.
- Include-path changes can mask accidental header name collisions between VDO root, `indexer`, and other kernel include paths.
- Object order usually should not matter for linking, but initialization dependencies in source code still need to be expressed explicitly rather than relying on list order.

## Test/Build Signals

- Build signal: `make M=drivers/md/dm-vdo` or a full kernel build with `CONFIG_DM_VDO=m/y` should compile every listed object and link `dm-vdo.o`.
- Maintenance signal: adding or removing VDO source files should be reflected here and in dependency-oriented tests that catch unresolved symbols.
- Configuration signal: with `CONFIG_DM_VDO=n`, none of these objects should be built.
