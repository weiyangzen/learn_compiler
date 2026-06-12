# Research: sources/linux/drivers/net/ethernet/emulex/Makefile

## Purpose

This Makefile connects the Emulex vendor directory to the be2net driver subdirectory in the Linux kernel build system. It descends into `benet/` when the `CONFIG_BE2NET` symbol is enabled.

## Important APIs/data structures

- `obj-$(CONFIG_BE2NET) += benet/` is the sole build rule.
- The rule relies on kbuild's `obj-*` convention to include a subdirectory based on a Kconfig symbol.

## Control flow

During kbuild traversal, if `CONFIG_BE2NET` is `y` or `m`, kbuild enters `drivers/net/ethernet/emulex/benet/`. If `CONFIG_BE2NET` is unset, no Emulex be2net objects are built from this directory.

## Dependencies

The Makefile depends on the `CONFIG_BE2NET` symbol from `benet/Kconfig` and on the `benet/Makefile` existing. It has no direct source-file dependencies itself.

## Integration points

The file integrates the vendor directory with kbuild and the nested be2net module build. It is the build-system counterpart to the top-level Emulex Kconfig gate.

## Risks

Any mismatch between `CONFIG_BE2NET` Kconfig visibility and this Makefile rule can prevent expected objects from building. Since the rule descends directly on `CONFIG_BE2NET`, disabling the vendor Kconfig gate hides configuration but does not introduce a separate Makefile symbol. Renaming the `benet` directory or module symbol requires updating this rule.

## Test/build signals

Expected signals are kbuild descending into `benet/` when `CONFIG_BE2NET=m` or `CONFIG_BE2NET=y`, and no Emulex objects emitted when it is unset. A module build should ultimately produce `be2net.ko` when configured as a module.
