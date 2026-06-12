# Research: sources/linux/drivers/pnp/pnpbios/Kconfig

## Purpose
This Kconfig file defines legacy x86 32-bit Plug and Play BIOS support and its optional procfs interface.

## Important APIs/data structures
- `PNPBIOS` is a bool prompt depending on `ISA && X86_32`, defaulting to no.
- `PNPBIOS_PROC_FS` is a bool prompt depending on `PNPBIOS && PROC_FS`.

## Control flow
When enabled, the top-level PNP Makefile enters `drivers/pnp/pnpbios/`; the procfs option adds the proc interface object.

## Dependencies
PNPBIOS is limited to 32-bit x86 ISA systems because it calls 16-bit protected-mode BIOS entry points and manages legacy ISA resources.

## Integration points
PNPBIOS coexists with ACPI in configuration, but the runtime core disables PNPBIOS when ACPI PNP is active. The procfs option exposes low-level BIOS access for debugging/tools.

## Risks
The help text explicitly warns the proc interface can be dangerous because direct writes bypass driver notification and buggy BIOSes can fault. Enabling PNPBIOS on systems better served by ACPI can duplicate or conflict with firmware resource reporting.

## Test/build signals
On eligible X86_32 ISA configs, `CONFIG_PNPBIOS=y` should build the backend. With `CONFIG_PNPBIOS_PROC_FS=y`, `proc.o` should be included and `/proc/bus/pnp` support should be present.
