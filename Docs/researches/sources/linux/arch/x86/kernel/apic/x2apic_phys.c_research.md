# Research: sources/linux/arch/x86/kernel/apic/x2apic_phys.c

## Purpose
`x2apic_phys.c` implements the physical-destination x2APIC driver. It supports x2APIC systems that either require or prefer physical destination mode instead of clustered logical mode.

## Important APIs/data structures
- Global policy state: `x2apic_phys`, `x2apic_max_apicid`.
- Setup helpers: `x2apic_set_max_apicid()`, `set_x2apic_phys_mode()`, `x2apic_fadt_phys()`.
- IPI routines: `x2apic_send_IPI()`, mask/allbutself helpers, shorthand all/allbutself/self.
- `x2apic_phys_probe()` and `x2apic_acpi_madt_oem_check()` determine selection.
- Driver object: `apic_x2apic_phys`.

## Control flow
- Early param `x2apic_phys` forces physical mode policy.
- ACPI FADT can also force physical mode when `ACPI_FADT_APIC_PHYSICAL` is set.
- `.probe()` accepts when x2APIC is active and physical mode is either forced, firmware-required, or already installed.
- IPI sends always target physical APIC IDs via x2APIC MSR writes.
- `x2apic_set_max_apicid()` updates both the global limit and the currently installed driver’s `max_apic_id` if it supports dynamic x2APIC limits.

## Dependencies
- Uses ACPI FADT data, per-CPU `x86_cpu_to_apicid`, x2APIC MSR helpers, and common APIC helpers from `local.h`.

## Integration points
- Selected by the common APIC probe/OEM path when x2APIC physical mode is needed.
- `apic.c` calls `x2apic_set_max_apicid()` when IRQ-remapping/hypervisor constraints change the maximum routable APIC ID.

## Risks
- Correctness depends on matching system policy: using physical mode when firmware requires it, and not exceeding `x2apic_max_apicid`.
- Without interrupt remapping, physical mode is the fallback for reaching more CPUs, so an incorrect limit can let unreachable CPUs come online.

## Test/build signals
- Boot parameter `x2apic_phys` and the FADT debug message are the primary runtime indicators.
- Requires `x2apic_mode` to be active before the driver is relevant.
