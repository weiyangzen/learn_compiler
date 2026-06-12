# Research: sources/linux/arch/x86/include/asm/acpi.h

## Purpose
This header is the main x86 ACPI interface contract. It publishes x86 ACPI globals, helper functions, arch-specific capability logic, and config-dependent stubs for the rest of the kernel and ACPI core.

## Important APIs/Data Structures
- Externs such as `acpi_lapic`, `acpi_ioapic`, `acpi_disabled`, `acpi_sci_flags`, and GSI registration hooks expose x86 ACPI runtime state.
- Helpers `disable_acpi()`, `acpi_noirq_set()`, and `acpi_disable_pci()` control ACPI feature shutdown.
- `acpi_processor_cstate_check()`, `arch_has_acpi_pdc()`, and `arch_acpi_set_proc_cap_bits()` encode x86 CPU capability policy for ACPI processor and power features.
- Root-pointer helpers `acpi_arch_set_root_pointer()` and `acpi_arch_get_root_pointer()` route through `x86_init`.
- `arch_apei_get_mem_attribute()` and `arch_apei_report_x86_error()` provide x86 APEI hooks.

## Control Flow
- With `CONFIG_ACPI`, the header exposes real globals and architecture helpers; without it, it provides constant or no-op stubs so callers compile cleanly.
- Capability helpers inspect CPU vendor/features and Xen state to decide how ACPI processor capabilities should be advertised.
- Wakeup-address handling can be skipped for Xen PV.

## Dependencies
- Pulls in x86 initialization, CPU feature, NUMA, MPS, MMU, IRQ-vector, and Xen headers.
- Optionally depends on APEI page-protection types when `CONFIG_ACPI_APEI` is enabled.

## Integration Points
- Used throughout x86 ACPI bring-up, suspend/resume, processor-power management, NUMA init, GSI routing, and APEI error handling.
- Bridges generic ACPI core code to x86 boot-time and runtime policy.

## Risks
- The header mixes policy and interface; seemingly small helper changes can affect suspend, processor power states, or Xen interop.
- Config-dependent stubs can conceal missing runtime support until feature combinations are exercised.

## Test/Build Signals
- ACPI-enabled and ACPI-disabled builds both matter because the header exposes different behaviors in each case.
- Runtime signals include proper MADT/LAPIC discovery, GSI routing, processor C-state limits, suspend behavior, and APEI memory attribute selection.
