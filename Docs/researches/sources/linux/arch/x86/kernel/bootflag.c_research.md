# Research: sources/linux/arch/x86/kernel/bootflag.c

## Purpose
This file implements the “Simple Boot Flag Specification 2.0” for x86 by reading and writing a CMOS-resident boot flag byte when firmware exposes the location. It validates parity/reserved bits and updates the flag to indicate boot progress and ISA PnP state.

## Important APIs/Data Structures
- Global `int sbf_port __initdata`: boot flag CMOS offset supplied elsewhere, typically during ACPI boot init.
- Helpers `sbf_write()`, `sbf_read()`, and `sbf_value_valid()` for parity-aware CMOS access.
- `sbf_init()`: architecture initcall that sanitizes and rewrites the boot flag value.
- Constants `SBF_RESERVED`, `SBF_PNPOS`, `SBF_BOOTING`, `SBF_DIAG`, `SBF_PARITY`.

## Control Flow
If `sbf_port` is unset, the code is inert. Otherwise `sbf_init()` runs as an `arch_initcall`, reads the current CMOS flag under `rtc_lock`, validates parity and reserved bits, logs a warning on invalid firmware data, clears reserved/booting/diagnostic bits, optionally sets the ISA PnP OS-present bit when `CONFIG_ISAPNP` is enabled, then writes the corrected value back with parity repaired.

## Dependencies
- CMOS/RTC access via `CMOS_READ`, `CMOS_WRITE`, and global `rtc_lock`.
- ACPI boot code or related platform setup that decides the `sbf_port` value.
- Kernel helpers for parity calculation and early init.

## Integration Points
- Consumes `sbf_port` set by platform boot code.
- Interacts with firmware through CMOS RAM and thus indirectly with BIOS/ACPI expectations around boot flags.

## Risks
- Incorrect `sbf_port` selection would write the wrong CMOS byte.
- The code assumes parity8 semantics and firmware compatibility with the simple boot flag spec; noncompliant firmware may still ignore or misuse the result.

## Test/Build Signals
- Built into the x86 kernel unconditionally for this subsystem.
- Boot logs show whether the simple boot flag value was considered invalid and what value was written.
- Real validation requires hardware/firmware that actually implements the specification.
