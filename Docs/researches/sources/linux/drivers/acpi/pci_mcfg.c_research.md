# Research: sources/linux/drivers/acpi/pci_mcfg.c

## Purpose
Parses the ACPI MCFG table and translates PCI root bridge segment/bus ranges into ECAM configuration-space resources and operations, including platform-specific quirk overrides.

## Important APIs/Data Structures
`struct mcfg_entry` stores one MCFG allocation entry. Under `CONFIG_PCI_QUIRKS`, `struct mcfg_fixup` describes OEM/segment/bus-range-specific ECAM overrides. Main entry points are `pci_mcfg_lookup()` and `pci_mmcfg_late_init()`.

## Control Flow
`pci_mmcfg_late_init()` calls `acpi_table_parse(ACPI_SIG_MCFG, pci_mcfg_parse)`. `pci_mcfg_parse()` validates the table, copies each `struct acpi_mcfg_allocation` into `pci_mcfg_list`, and saves OEM identifiers for quirk matching. At runtime `pci_mcfg_lookup()` prefers `_CBA`/`root->mcfg_addr`, otherwise scans `pci_mcfg_list` for a covering segment+bus range, synthesizes the MMCONFIG resource, and finally runs `pci_mcfg_apply_quirks()` so a quirk can replace either the resource window or `pci_ecam_ops`.

## Dependencies
Depends on ACPI table parsing, `struct acpi_pci_root` from the PCI root layer, generic PCI ECAM ops, and arch/platform quirk ops compiled elsewhere. Quirk matching uses MCFG OEM ID, OEM table ID, revision, segment, and bus range.

## Integration Points
Called by PCI root-bridge code when building host bridges from ACPI. Quirk entries bind this file to arm64, loongarch, and vendor-specific ECAM implementations without changing generic PCI root logic.

## Risks
If firmware omits MCFG coverage and no quirk fabricates a resource, lookup fails with `-ENXIO`. Quirk matching is table-driven and exact; stale OEM strings or revision mismatches can silently select generic ECAM ops for hardware that needs custom accessors.

## Test/Build Signals
Boot-time log `MCFG table detected, N entries` confirms parsing. Successful integration typically leads to valid ECAM resources during PCI root enumeration; quirk hits log `MCFG quirk: ECAM at ... with ...`.
