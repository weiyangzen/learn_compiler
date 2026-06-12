# Research: sources/linux/arch/arm64/boot/dts/sophgo/Makefile

## Purpose
This Makefile adds the Sophgo SG2000 evaluation-board DTB to the arm64 build.

## Important APIs/data structures
It is a single declarative kbuild assignment: `dtb-$(CONFIG_ARCH_SOPHGO) += sg2000-milkv-duo-module-01-evb.dtb`.

## Control flow
When `CONFIG_ARCH_SOPHGO` is enabled, kbuild includes this DTB in the global `dtbs` target.

## Dependencies
It depends on the Sophgo architecture config symbol and the matching DTS source file.

## Integration points
Integration is minimal but important: it is the only link from this subtree to generated DTB artifacts.

## Risks
Single-entry manifests are easy to overlook during board renames or when adding follow-on variants. A typo here simply removes the expected DTB from builds.

## Test/build signals
`make dtbs` should emit `sg2000-milkv-duo-module-01-evb.dtb` whenever `CONFIG_ARCH_SOPHGO` is enabled.
