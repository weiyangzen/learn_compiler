# Research: sources/linux/drivers/clk/ingenic/Makefile

## Purpose
This Makefile maps Ingenic clock-related Kconfig symbols to the actual object files that implement the shared CGU core, per-SoC CGU descriptions, the PM syscore helper, and the TCU clock driver.

## Important APIs and data structures
- `obj-$(CONFIG_INGENIC_CGU_COMMON) += cgu.o pm.o` ties all SoC-specific CGU drivers to the shared registration logic and suspend helper.
- Each `obj-$(CONFIG_INGENIC_CGU_<SOC>) += <soc>-cgu.o` line binds one SoC selector to one implementation file.
- `obj-$(CONFIG_INGENIC_TCU_CLK) += tcu.o` keeps the TCU driver independently selectable.

## Control flow
- Kbuild evaluates the `CONFIG_*` symbols produced by `ingenic/Kconfig`.
- If a specific SoC is enabled, Kbuild includes the common support objects plus the corresponding SoC description object.
- The result is a compositional build: SoC description files depend on `cgu.o` and `pm.o`, but only `tcu.o` stands alone.

## Dependencies
- Kbuild object-selection semantics.
- Symbol definitions from `drivers/clk/ingenic/Kconfig`.
- Source files in the same directory whose names must stay synchronized with these assignments.

## Integration points
- This file is the bridge between configuration and compilation for the Ingenic clock subtree.
- It encodes the intended layering: common CGU infrastructure, per-SoC tables, optional TCU clocks.

## Risks
- The mapping is small but fragile: renaming a source file or config symbol without updating this file breaks the build silently until that config is exercised.
- Because `pm.o` is tied to `INGENIC_CGU_COMMON`, every CGU-enabled SoC picks up the shared syscore PM behavior automatically.

## Test/build signals
- Primary signal is whether the expected object files appear in a configured build.
- `make oldconfig` plus a targeted Ingenic config should pull in the correct objects with no unresolved symbols against `cgu.o` or `pm.o`.
- There are no runtime semantics here beyond whether the right code was compiled in.
