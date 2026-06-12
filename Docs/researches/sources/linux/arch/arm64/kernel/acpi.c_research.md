# Research: sources/linux/arch/arm64/kernel/acpi.c

## Purpose
- Implements ARM64-specific low-level ACPI boot handling, EFI-backed ACPI memory mapping, PSCI conduit detection, SPCR console setup, GHES SEA handoff, and ACPI CPU-ID helpers.

## Important APIs/data structures
- `parse_acpi()` handles the early `acpi=` kernel parameter, setting flags for `off`, `on`, `force`, and `nospcr`.
- `__acpi_map_table()` and `__acpi_unmap_table()` provide early ACPI table mapping via early memremap APIs.
- `acpi_psci_present()` and `acpi_psci_use_hvc()` decode FADT boot flags.
- `acpi_boot_table_init()` is the central boot-time policy function that decides whether to enable ACPI, validates FADT, parses SPCR and BGRT, and seeds hibernation metadata.
- `__acpi_get_mem_attribute()` and `acpi_os_ioremap()` translate EFI attributes into ARM64 page protections for AML or runtime mappings.
- `apei_claim_sea()`, `arch_reserve_mem_area()`, `acpi_get_cpu_uid()`, and `get_cpu_for_acpi_id()` expose later integration hooks.

## Control flow
- Boot starts by parsing `acpi=` and checking whether the device tree is only a stub. If ACPI is allowed, `acpi_boot_table_init()` enables ACPI, runs `acpi_table_init()`, performs FADT sanity checks, and disables ACPI again unless forced.
- When ACPI stays enabled, the code optionally extracts the FACS hardware signature for hibernation, parses SPCR for console selection, and may parse BGRT.
- For runtime mappings `acpi_os_ioremap()` walks the EFI memory map, rejects mappings that cross regions or wrongly cover linear kernel memory, chooses page protections from EFI attributes, and then calls `__ioremap_prot()`.
- SEA handling temporarily enters an NMI-like context, asks GHES whether the abort belongs to firmware-first APEI, and either runs deferred irq work immediately or reports in-progress handling.

## Dependencies
- Depends on ACPI core tables and interpreter support, EFI memory map and attributes, early FDT parsing, GHES APEI, memblock, IRQ work, PSCI-related flags, and ARM64 DAIF helpers.

## Integration points
- Invoked from architecture boot setup and later queried by ACPI hotplug, CPU enumeration, AML mapping paths, hibernation, console setup, and KVM or fault handlers that want firmware-first SEA routing.

## Risks
- The ACPI-versus-device-tree policy is early-boot critical; enabling ACPI on a non-stub DT system or disabling it unexpectedly can change the entire hardware description path.
- EFI memory attribute translation and remapping rules are security-sensitive because they decide whether ACPI or AML can access code, data, or nominally unmapped regions.
- SEA handling runs in unusual interrupt context and can queue work it cannot immediately finish if the interrupted context had IRQs masked.

## Test/build signals
- Visible build and config gates include `CONFIG_ACPI`, `CONFIG_ACPI_NUMA`, `CONFIG_ACPI_BGRT`, `CONFIG_HIBERNATION`, and `CONFIG_ACPI_APEI_GHES`.
- Boot logs around FADT validation, SPCR parsing, and ACPI enablement are the main runtime signals for this file.
