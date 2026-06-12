# Research: sources/linux/drivers/soc/fujitsu/Kconfig

## Purpose
This Kconfig fragment introduces the Fujitsu SoC driver menu and the `A64FX_DIAG` option. The option enables support for diagnostic interrupts on Fujitsu A64FX systems.

## Important APIs and Data Structures
The primary build symbol is `CONFIG_A64FX_DIAG`, a boolean option. It depends on `ARM64` and `ACPI`, matching the ACPI-only A64FX diagnostic platform driver.

## Control Flow
Kconfig presents the "fujitsu SoC drivers" menu, exposes the A64FX diagnostic driver option when dependencies are satisfied, and defaults to disabled unless selected by configuration.

## Dependencies
The symbol requires 64-bit ARM and ACPI support. It does not select any other symbols itself.

## Integration Points
The Fujitsu Makefile consumes `CONFIG_A64FX_DIAG` to build `a64fx-diag.o`. Enabling it makes the ACPI id in `a64fx-diag.c` available to bind.

## Risks
The help text describes a panic/kdump-oriented diagnostic interrupt path, so enabling this option changes platform behavior when BMC diagnostic requests arrive. Because it is bool rather than tristate, it is built in when enabled.

## Test and Build Signals
Configuration tests should verify the option only appears with `ARM64` and `ACPI`, and that enabling it compiles `drivers/soc/fujitsu/a64fx-diag.o`.
