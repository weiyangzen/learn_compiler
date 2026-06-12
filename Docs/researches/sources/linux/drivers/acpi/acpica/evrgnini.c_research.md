# Research: sources/linux/drivers/acpi/acpica/evrgnini.c

## Purpose
`evrgnini.c` contains address-space-specific region setup routines and region initialization support. It builds per-region contexts for default handlers, derives PCI configuration addressing from namespace objects such as `_ADR`, `_SEG`, `_BBN`, and root-bridge IDs, identifies PCI root bridges, and binds newly created regions to the closest installed handler while triggering `_REG` connect semantics.

## Important APIs And Data Structures
- Setup routines: `acpi_ev_system_memory_region_setup()`, `acpi_ev_io_space_region_setup()`, `acpi_ev_pci_config_region_setup()`, `acpi_ev_pci_bar_region_setup()`, `acpi_ev_cmos_region_setup()`, `acpi_ev_data_table_region_setup()`, `acpi_ev_default_region_setup()`.
- Helper: `acpi_ev_is_pci_root_bridge()`.
- Main region-binding entry: `acpi_ev_initialize_region()`.
- Region contexts include `struct acpi_mem_space_context`, linked `struct acpi_mem_mapping` entries, `struct acpi_pci_id`, and `struct acpi_data_table_mapping`.
- Region and handler operand objects, plus namespace nodes, are the core runtime objects manipulated.

## Control Flow
Each setup routine implements the `acpi_adr_space_setup` contract. System-memory setup allocates a memory-space context on activation and, on deactivation, unmaps and frees all cached mappings. I/O and default setup simply propagate handler context on activation and clear it on deactivation. Data-table setup allocates a tiny context wrapper around the region’s table pointer. PCI BAR and CMOS setup currently return success without building additional context.

`acpi_ev_pci_config_region_setup()` is the most involved. It validates that a handler is installed, handles deactivation by freeing the cached `struct acpi_pci_id`, and on activation determines the relevant PCI root bridge. If the handler is still installed on the namespace root, it walks upward looking for a PCI root bridge via `acpi_ev_is_pci_root_bridge()` and opportunistically installs a PCI config handler on that bridge. If region setup was completed by that installation, it exits early; otherwise it allocates a `struct acpi_pci_id`, finds the enclosing device node, evaluates `_ADR`, `_SEG`, and `_BBN`, and finishes derivation through `acpi_hw_derive_pci_id()`.

`acpi_ev_is_pci_root_bridge()` detects PCI root bridges by evaluating `_HID` and then `_CID`, checking returned IDs against ACPICA’s PCI-root-bridge matcher.

`acpi_ev_initialize_region()` is the binding-time orchestrator. It skips already initialized regions, marks the region object initialized, walks upward from the region’s parent node, and for each device/processor/thermal object looks for a handler matching the region’s space ID. On the first match it attaches the region to that handler, temporarily exits the interpreter, runs `_REG(CONNECT)`, re-enters the interpreter, and returns success. If no handler is found, it leaves the region initialized-but-unbound, which ACPICA tolerates because handlers may appear later.

## Dependencies
- Namespace evaluation helpers for `_ADR`, `_SEG`, `_BBN`, `_HID`, and `_CID`.
- Handler lookup/attachment logic from `evhandler.c` and `evregion.c`.
- Hardware PCI-ID derivation helper and default handler implementations from interpreter/hardware layers.
- Interpreter leave/re-enter helpers for `_REG` execution safety.

## Integration Points
- Default handler installation in `evhandler.c` wires these setup routines into handler objects.
- `evregion.c` invokes these setup routines lazily on first region access.
- `dswload2.c` calls `acpi_ev_initialize_region()` after creating region objects so address-space availability is reflected immediately when possible.
- PCI root-bridge discovery here supports module-level and early-boot AML that needs PCI config space before full PCI enumeration.

## Risks
- PCI config setup relies on multiple namespace methods and on dynamic handler migration from root to root bridge; this is one of the more compatibility-sensitive ACPICA paths.
- `acpi_ev_initialize_region()` marks a region initialized even when no handler exists yet, so later handler installation must not assume the region was never seen before.
- The documented spec-compatibility caveat around automatic `_REG` execution means callers need to preserve current invocation timing to avoid regressions.
- System-memory deactivation must free every cached mapping; leaks here accumulate across region detach/reattach cycles.

## Test/Build Signals
- Runtime diagnostics clearly report failures to install PCI config handlers, derive PCI IDs, or find handlers for region types.
- Good tests include PCI config regions under nested scopes, root-installed versus bridge-installed PCI handlers, `_HID/_CID`-based root-bridge detection, absent-handler late binding, and repeated activate/deactivate cycles for memory and data-table regions.
- `ACPI_PCI_CONFIGURED` and platform namespace content materially affect behavior, so configuration and firmware-shape coverage matter.
