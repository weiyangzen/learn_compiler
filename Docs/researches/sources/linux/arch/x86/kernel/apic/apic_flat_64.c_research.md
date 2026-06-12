# Research: sources/linux/arch/x86/kernel/apic/apic_flat_64.c

## Purpose
`apic_flat_64.c` defines the default 64-bit “physical flat” APIC driver. It provides a basic non-logical-destination LAPIC implementation for x86-64 systems using memory-mapped APIC access and physical destination IPIs.

## Important APIs/data structures
- `physflat_get_apic_id()`: extracts an 8-bit APIC ID from register contents.
- `physflat_probe()` and `physflat_acpi_madt_oem_check()`: trivially accept this driver.
- `apic_physflat`: `struct apic` instance that sets destination mode, IPI callbacks, APIC accessors, and wait helpers.
- Global `struct apic *apic` initially points at `apic_physflat`.

## Control flow
- The driver always reports itself as available via `.probe = physflat_probe`.
- During APIC driver probing on x86-64, this implementation acts as the fallback/default unless a more specific driver installs first.
- Runtime LAPIC operations route through physical-destination IPI helpers and MMIO register accessors.

## Dependencies
- Reuses shared helpers from `apic_common.c` and `ipi.c`.
- Uses MMIO APIC operations from the generic APIC layer: `native_apic_mem_read/write/eoi`, `native_apic_icr_*`, and ICR wait helpers.

## Integration points
- Registered with the APIC driver table through `apic_driver(apic_physflat)`.
- Supplies the initial global `apic` pointer for the x86-64 APIC subsystem before driver overrides.

## Risks
- `.probe()` and `.acpi_madt_oem_check()` both accept unconditionally, so ordering in the APIC-driver table matters; more specialized drivers must run before this fallback if they are intended to win.
- `max_apic_id = 0xFE` reflects non-x2APIC addressing limits and is unsuitable for large-ID systems without switching drivers.

## Test/build signals
- Always-on fallback behavior is the main runtime signal.
- The exported global `apic` symbol indicates the rest of the subsystem assumes this driver is installed unless a probe later replaces it.
