# Research: sources/linux/drivers/net/ethernet/emulex/benet/Makefile

## Purpose

This Makefile defines the be2net kbuild target and the implementation objects linked into it. It builds the Emulex/ServerEngines BladeEngine/OneConnect network driver as `be2net.o` when `CONFIG_BE2NET` is enabled.

## Important APIs/data structures

- `obj-$(CONFIG_BE2NET) += be2net.o` declares the final kbuild target.
- `be2net-y := be_main.o be_cmds.o be_ethtool.o be_roce.o` lists the constituent objects always linked into `be2net.o` for enabled builds.

## Control flow

When kbuild enters this directory with `CONFIG_BE2NET=y` or `m`, it builds the four listed object files and links them into `be2net.o`; module builds package that target as `be2net.ko`. If `CONFIG_BE2NET` is unset, no target is produced.

## Dependencies

The Makefile depends on `CONFIG_BE2NET` from Kconfig and on source files corresponding to `be_main.o`, `be_cmds.o`, `be_ethtool.o`, and `be_roce.o`. Those implementation files share headers such as `be.h`, `be_hw.h`, and `be_roce.h`.

## Integration points

This is the build integration point for the be2net driver implementation. It connects Kconfig selection to the object files that implement core netdev behavior, firmware commands, ethtool support, and RoCE coordination.

## Risks

All four objects are included unconditionally when `BE2NET` is enabled, so feature gating must happen inside C preprocessor logic or implementation code rather than through this Makefile. Removing or renaming any object requires updating this list. Since `be_roce.o` is always linked, RoCE stubs or guards must compile even when runtime RoCE support is not active.

## Test/build signals

Build signals include successful compilation of each listed object and successful link of `be2net.o` or `be2net.ko`. Configuration tests should verify no objects are built when `CONFIG_BE2NET` is unset and that built-in versus module output follows the tristate value.
