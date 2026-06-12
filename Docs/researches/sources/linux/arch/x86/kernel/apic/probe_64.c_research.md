# Research: sources/linux/arch/x86/kernel/apic/probe_64.c

## Purpose
`probe_64.c` implements APIC driver selection on x86-64. It coordinates early interrupt-remapping/x2APIC enablement with probe-time driver installation and ACPI OEM-based driver overrides.

## Important APIs/data structures
- `x86_64_probe_apic()`: main x86-64 APIC probe routine.
- `default_acpi_madt_oem_check()`: scans APIC drivers for a MADT OEM match and installs the matching driver.

## Control flow
- `x86_64_probe_apic()` first calls `enable_IR_x2apic()` so remapping/x2APIC state is settled before driver probing.
- It then scans the APIC-driver table and installs the first driver with a present `.probe()` callback that returns success.
- `default_acpi_madt_oem_check()` is called from ACPI parsing paths to give drivers a chance to select themselves based on OEM identifiers before the generic probe fallback runs.

## Dependencies
- Uses the APIC driver registry and `apic_install_driver()`.
- Depends on `enable_IR_x2apic()` from `apic.c`.

## Integration points
- Called from `apic_intr_mode_init()` during BSP APIC initialization.
- ACPI MADT parsing can install specialized drivers such as Numachip or x2APIC variants through `default_acpi_madt_oem_check()`.

## Risks
- Ordering is important: enabling remapping/x2APIC before probing affects which drivers’ `.probe()` functions will succeed.
- OEM-check callbacks are authoritative enough to switch the installed driver before normal probing.

## Test/build signals
- Small but central boot-path file for 64-bit APIC selection.
- No standalone logging beyond what the called driver-install and remapping paths emit.
