# Research: sources/linux/arch/arm/probes/Makefile

## Purpose
This Makefile defines how ARM instruction-decoder support for kprobes and uprobes is built. It selects the shared decoder, ARM decoder, Thumb decoder, and probe subdirectories based on configuration and kernel instruction-set mode.

## Important APIs/data structures
- `obj-$(CONFIG_UPROBES) += decode.o decode-arm.o uprobes/`
- `obj-$(CONFIG_KPROBES) += decode.o kprobes/`
- `ifdef CONFIG_THUMB2_KERNEL`
  - `obj-$(CONFIG_KPROBES) += decode-thumb.o`
- `else`
  - `obj-$(CONFIG_KPROBES) += decode-arm.o`
- This means `decode-arm.o` is always built for uprobes, while kprobes pick ARM-only or Thumb-aware decoding depending on kernel mode.

## Control flow
- Kbuild evaluates configuration symbols to decide which decoder objects are compiled.
- The selection logic distinguishes:
  - uprobes support, which always needs `decode-arm.o`
  - kprobes support, which always needs `decode.o` and a probe backend directory
  - Thumb-2 kernel builds, which add `decode-thumb.o` instead of ARM-only kprobe decoding
- The Makefile therefore shapes which decoder tables and entry points are even available to the rest of the probe subsystem.

## Dependencies
- Depends on `CONFIG_UPROBES`, `CONFIG_KPROBES`, and `CONFIG_THUMB2_KERNEL`.
- Coordinates the build of `decode-arm.c`, `decode-thumb.c`, and supporting directories.

## Integration points
- This file is the build-time bridge between architecture probe support and Kconfig choices.
- The conditional inclusion explains why both `decode-arm.*` and `decode-thumb.*` exist: ARM decode logic is always relevant, while Thumb decode is only needed for Thumb-2 kernels.
- It also ties the standalone decoder objects to the higher-level `kprobes/` and `uprobes/` subtrees.

## Risks
- Misconfigured object selection would fail late, for example by building kprobe code without the needed instruction decoder for the active ISA mode.
- The asymmetry between kprobes and uprobes means changes to `decode-arm.c` can affect both, while `decode-thumb.c` only affects Thumb-2 kprobes.

## Test/build signals
- Useful build matrix:
  - `CONFIG_UPROBES=y` should include `decode.o`, `decode-arm.o`, and `uprobes/`
  - `CONFIG_KPROBES=y`, `CONFIG_THUMB2_KERNEL=n` should include `decode.o`, `decode-arm.o`, and `kprobes/`
  - `CONFIG_KPROBES=y`, `CONFIG_THUMB2_KERNEL=y` should include `decode.o`, `decode-thumb.o`, and `kprobes/`
- Missing-symbol or undefined-reference failures are strong signals that object selection no longer matches probe subsystem expectations.
