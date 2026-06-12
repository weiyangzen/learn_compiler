# Research: sources/linux/tools/power/cpupower/debug/kernel/Makefile

## Purpose

This Makefile builds an optional kernel module for testing TSC delay behavior across cpufreq transitions.

## Important APIs and Data Structures

It sets `KDIR` to the running kernel build tree, `KMISC` to a cpufrequtils module install directory, and conditionally adds `cpufreq-test_tsc.o` to `obj-m` when `CONFIG_X86_TSC=y` is supplied.

## Control Flow

The default and `all` targets invoke the kernel build system with `M=$(CURDIR)`. `clean` removes module build artifacts, and `install` copies built `.ko` files then runs `depmod -a`.

## Dependencies

It depends on kernel headers/build tree for the running kernel and configuration variables passed from the environment or make command line.

## Integration Points

It uses the standard external module build interface and installs into a cpufrequtils-specific module directory.

## Risks

If `CONFIG_X86_TSC` is not set in the make environment, `obj-m` stays empty. Building against a kernel different from the running kernel can produce unusable modules.

## Test and Build Signals

Signals include `.ko` creation when enabled, clean removal of generated module files, and successful `depmod` after install.
