# Research: sources/linux/arch/x86/kernel/mpparse.c

## Purpose
This file parses Intel Multiprocessor Specification (MPS) floating pointers and configuration tables on x86, registers CPUs/buses/IOAPICs/interrupt sources from those tables, synthesizes default topologies when firmware uses predefined configurations, and optionally rewrites broken MP tables late in boot.

## Important APIs/data structures
- Discovery state: `mpf_base`, `mpf_found`, `num_procs`.
- Validation/parsing helpers:
  - `mpf_checksum()`
  - `smp_check_mpc()`
  - `smp_read_mpc()`
  - `check_physptr()`
  - `mpparse_get_smp_config()`
  - `mpparse_find_mptable()`
- Entry handlers:
  - `MP_processor_info()`
  - `MP_bus_info()`
  - `MP_ioapic_info()`
  - `MP_lintsrc_info()`
- Default-table synthesis:
  - `construct_default_ioirq_mptable()`
  - `construct_ioapic_table()`
  - `construct_default_ISA_mptable()`
- Update/repair path:
  - `replace_intsrc_all()`
  - `update_mp_table()`
  - early params `update_mptable` / `alloc_mptable`

## Control flow
Boot-time discovery scans standard physical ranges and the EBDA for a 16-byte MP floating pointer via `mpparse_find_mptable()`. When found, later parsing flows through `mpparse_parse_early_smp_config()` and `mpparse_parse_smp_config()`, which validate the floating pointer and either synthesize a default topology from `feature1` or map and parse the full MP configuration table. Parsing registers LAPIC IDs, buses, IOAPICs, and interrupt routing entries unless ACPI already provided equivalent LAPIC/IOAPIC data. If explicit IRQ entries are missing, the code can synthesize ISA defaults and optionally infer PCI trigger mode from ELCR. A late init path can rewrite broken MP interrupt-source entries in place or into a newly allocated table, updating checksums and optionally relocating the floating pointer.

## Dependencies
- Early memory mapping and memblock reservation.
- APIC/IOAPIC registration, BIOS EBDA lookup, and E820/setup infrastructure.
- Optional ACPI coexistence rules and PCI IRQ-routing support.
- Late param parsing and memory allocation for MP table repair.

## Integration points
- Feeds x86 SMP and IOAPIC initialization when ACPI is absent or incomplete.
- Shares topology registration with the same underlying CPU/IOAPIC subsystems used by other firmware paths.
- Late MP-table rewrite path integrates with PCI IRQ routing (`pci=routeirq`) and ACPI-derived `mp_irqs`.

## Risks
- MPS is legacy firmware infrastructure with many BIOS quirks; the parser contains numerous fallback paths that can still produce incomplete topology.
- ACPI/MPS interaction is intentionally conservative; mixed or partial firmware data can suppress parts of MPS parsing.
- The late MP-table update logic mutates firmware-originated structures and depends on writable mappings or alternate storage, which is inherently fragile.

## Test/build signals
- Boot logs should show discovery of the MP floating pointer, spec version, OEM/product IDs, and processor count.
- Systems lacking ACPI or using broken legacy MP tables are the main runtime users.
- Early param paths `update_mptable` and `alloc_mptable` are specialized but visible through late-init logging and changed IRQ routing behavior.
