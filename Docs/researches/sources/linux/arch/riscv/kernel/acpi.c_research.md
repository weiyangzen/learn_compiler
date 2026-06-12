# Research: sources/linux/arch/riscv/kernel/acpi.c

## Purpose
Implements RISC-V ACPI bring-up: boot-parameter handling, ACPI table enablement and sanity checks, MADT RINTC caching, ACPICA table mapping, and ACPI-backed PCI/CPU helper glue.

## Important APIs/Data Structures
- Callable helpers and entry points include `EXPORT_SYMBOL`, `parse_acpi`, `early_param`, `acpi_fadt_sanity_check`, `acpi_boot_table_init`, `acpi_parse_madt_rintc`.
- Key types or ABI containers include `struct acpi_madt_rintc`, `struct acpi_table_header`, `struct acpi_table_fadt`, `union acpi_subtable_headers`, `struct pci_bus`.

## Control Flow
Execution starts from the `early_param("acpi", parse_acpi)` hook, then `acpi_boot_table_init()` decides whether to enable ACPI, runs `acpi_table_init()` plus `acpi_fadt_sanity_check()`, and selects SPCR or DT console setup accordingly. Later boot code calls `acpi_init_rintc_map()` to cache MADT RINTC entries, ACPICA uses `__acpi_map_table()` and `acpi_os_ioremap()` for physical mappings, and runtime helpers such as `raw_pci_read()`, `raw_pci_write()`, and `acpi_get_cpu_uid()` expose ACPI-derived topology data to PCI and NUMA code.

## Dependencies
- Explicit includes: `linux/acpi.h`, `linux/efi-bgrt.h`, `linux/efi.h`, `linux/io.h`, `linux/memblock.h`, `linux/of_fdt.h`, `linux/pci.h`, `linux/serial_core.h`.
- Compile-time behavior is gated by `CONFIG_ACPI_BGRT`, `CONFIG_SMP`, `CONFIG_PCI`.

## Integration Points
Called from architecture boot setup and consumed by ACPICA, PCI config-space access, CPU topology, and NUMA discovery. The cached `cpu_madt_rintc` array is a bridge between firmware tables and later RISC-V CPU enumeration code.

## Risks
Firmware contract drift is the main risk: missing FADT 6.6 features, malformed EFI memory descriptors, or bad MADT RINTC data can disable ACPI or produce wrong CPU/PXM mappings. The ioremap path also has to avoid remapping normal kernel memory with unsafe permissions.

## Test/Build Signals
Built only with `CONFIG_ACPI` via `arch/riscv/kernel/Makefile`. Boot logs around FADT, SPCR, BGRT, and SRAT/MADT parsing are the main runtime signals.
