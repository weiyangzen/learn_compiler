# Research: sources/linux/drivers/pnp/pnpacpi/Kconfig

## Purpose
This Kconfig file enables ACPI-backed PNP device enumeration.

## Important APIs/data structures
`PNPACPI` is a bool that defaults to `(PNP && ACPI)`.

## Control flow
When PNP and ACPI are enabled, this symbol defaults on and causes the PNP Makefile to build the pnpacpi backend.

## Dependencies
The expression relies on the top-level PNP and ACPI symbols. No separate prompt is provided, so it is an automatic backend.

## Integration points
The symbol selects `drivers/pnp/pnpacpi/` from the top-level PNP Makefile.

## Risks
Default-on ACPI PNP disables PNPBIOS in the PNPBIOS init path, so configuration affects which firmware interface enumerates platform devices. Disabling ACPI PNP can expose legacy PNPBIOS paths on old x86 systems.

## Test/build signals
With `CONFIG_PNP=y` and `CONFIG_ACPI=y`, `CONFIG_PNPACPI=y` should be set and `pnpacpi` objects should compile.
