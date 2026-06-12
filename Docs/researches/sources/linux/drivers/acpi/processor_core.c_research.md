# Research: sources/linux/drivers/acpi/processor_core.c

## Purpose
This file is the ACPI processor identity translation layer. It maps ACPI processor IDs and namespace handles to architecture-specific physical CPU identifiers, converts those physical identifiers to Linux CPU numbers, and optionally resolves IOAPIC IDs for hotplug.

## Important APIs/Data Structures
- `get_madt_table()` lazily caches the MADT pointer for repeated runtime lookups.
- `map_lapic_id()`, `map_x2apic_id()`, `map_lsapic_id()`, `map_gicc_mpidr()`, `map_rintc_hartid()`, and `map_core_pic_id()` decode one MADT subtable type each.
- `map_madt_entry()` walks MADT subtables and returns a `phys_cpuid_t`.
- `map_mat_entry()` evaluates `_MAT` on a device handle and reuses the same per-entry mapping helpers.
- Exported interfaces are `acpi_get_phys_id()`, `acpi_map_cpuid()`, and `acpi_get_cpuid()`.
- Under `CONFIG_ACPI_HOTPLUG_IOAPIC`, `acpi_get_ioapic_id()` resolves IOAPIC ID plus physical address from `_MAT` or MADT.

## Control Flow
- `acpi_get_phys_id()` first tries `_MAT` for a handle-local override and falls back to the cached MADT.
- `acpi_get_cpuid()` composes `acpi_get_phys_id()` with `acpi_map_cpuid()` to reach a Linux CPU index.
- `acpi_map_cpuid()` handles SMP and UP separately; on UP it special-cases firmware that exposes multiple processor handles without any MADT or `_MAT`.
- IOAPIC lookup follows the same preference order: device `_MAT` first, global MADT second.

## Dependencies
- Relies on ACPI table accessors like `acpi_get_table()`, `acpi_put_table()`, and AML evaluation via `acpi_evaluate_object()`.
- Uses architecture-defined MADT record formats from `linux/acpi.h` and processor-wide declarations from `acpi/processor.h`.
- CPU-number conversion depends on `cpu_physical_id()` and possible-CPU iteration.

## Integration Points
- Exported CPU-ID helpers are consumed by the broader ACPI processor stack and by architecture bring-up code that needs to match namespace objects to CPUs.
- The RISC-V path is visible here through `ACPI_MADT_TYPE_RINTC`, so this file is one of the generic places where RISC-V ACPI hooks into the common processor code.
- IOAPIC lookup supports ACPI IOAPIC hotplug users when enabled.

## Risks
- Mapping correctness depends on firmware supplying consistent `_MAT` and MADT contents; mismatches can silently redirect namespace devices to the wrong CPU.
- The MADT parser advances by `header->length` without extra defensive validation beyond the table-end check, so malformed firmware is still a risk surface.
- UP fallback behavior is intentionally permissive for `acpi_id == 0`; that is compatibility-driven and could hide firmware defects.

## Test/Build Signals
- Build behavior changes with `CONFIG_SMP` and `CONFIG_ACPI_HOTPLUG_IOAPIC`.
- `acpi_map_madt_entry()` and `acpi_get_madt_revision()` are `__init`, indicating early-boot consumers.
- `acpi_get_phys_id()` and `acpi_get_cpuid()` are exported with `EXPORT_SYMBOL_GPL`, which signals expected cross-file use and ABI relevance inside the kernel.
