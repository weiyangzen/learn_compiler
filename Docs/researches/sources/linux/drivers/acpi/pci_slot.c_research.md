# Research: sources/linux/drivers/acpi/pci_slot.c

## Purpose
Provides lightweight ACPI-backed PCI slot enumeration by walking device nodes below a PCI bridge, detecting `_SUN`-described slots, and creating matching `struct pci_slot` objects.

## Important APIs/Data Structures
`struct acpi_pci_slot` ties a `struct pci_slot` to a global list entry. Main functions are `acpi_pci_slot_enumerate()`, `acpi_pci_slot_remove()`, and `acpi_pci_slot_init()`. Internal helpers `check_slot()` and `register_slot()` implement ACPI namespace inspection.

## Control Flow
`acpi_pci_slot_enumerate()` gets the bridge ACPI handle and walks one namespace level with `acpi_walk_namespace()`. For each child, `check_slot()` optionally evaluates `_STA` first on DMI-selected systems, requires `_ADR`, and then requires `_SUN`; `register_slot()` deduplicates slots by bus+device number and creates a kernel PCI slot named from the `_SUN` value. Removal iterates `slot_list`, destroys all slots associated with a bus, and drops the extra bus device reference.

## Dependencies
Depends on ACPI `_ADR`, `_SUN`, and optionally `_STA`, Linux PCI slot APIs, and DMI matching. It also relies on ACPI handles being attached to bridge devices by the broader ACPI/PCI root infrastructure.

## Integration Points
Used by PCI enumeration paths that want user-visible slot objects for ACPI-described slots. The DMI quirk for Fujitsu PRIMEQUEST changes the ordering of `_STA` vs `_SUN` evaluation to avoid firmware-specific `_SUN` failures.

## Risks
Slot detection is intentionally narrow: no `_SUN` means no slot, and the walk only covers one namespace level. Firmware returning inconsistent `_ADR` or `_SUN` data can create missing or misleading slot identities.

## Test/Build Signals
The main runtime signal is whether `pci_create_slot()` succeeds and slot entries appear in the PCI slot subsystem. `acpi_pci_slot_init()` only installs the DMI quirk; there is no dedicated module init log beyond debug output.
