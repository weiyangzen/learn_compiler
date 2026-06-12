# Research: sources/linux/drivers/pci/ecam.c

## Purpose
This file implements generic PCI ECAM config-window management. It allocates and maps ECAM windows, provides bus add/remove hooks for per-bus mapping on 32-bit systems, maps bus/devfn/register tuples to config addresses, and exports generic ECAM PCI operations.

## Important APIs/data structures
- `pci_ecam_create()` reserves an ECAM memory region, allocates `struct pci_config_window`, maps config space, and runs optional platform init.
- `pci_ecam_free()` unmaps and releases a config window.
- `pci_ecam_map_bus()` implements `pci_ops::map_bus`.
- `pci_generic_ecam_ops` provides generic add/remove/map/read/write operations.
- `pci_32b_ops` and `pci_32b_read_ops` provide ACPI quirk variants for non-compliant 32-bit access devices.

## Control flow
Creation validates the bus range, defaults `bus_shift` to the standard ECAM shift when unspecified, trims the bus range if the memory resource is too small, reserves the ECAM area, and maps either the full range or an array of per-bus mappings depending on word size. On 32-bit systems, `pci_ecam_add_bus()` maps each bus window lazily and `pci_ecam_remove_bus()` unmaps it. Config access calls `pci_ecam_map_bus()`, which bounds-checks the bus and computes the ECAM offset.

## Dependencies
- Depends on `linux/pci-ecam.h` for `struct pci_config_window`, `struct pci_ecam_ops`, ECAM shifts, masks, and `PCIE_ECAM_OFFSET`.
- Uses PCI config accessors such as `pci_generic_config_read()` and `pci_generic_config_write()`.
- Uses `pci_remap_cfgspace()` to get PCI configuration-space memory attributes.

## Integration points
- Used by generic host controllers and platform-specific ECAM drivers through `pci_ecam_ops`.
- Host-common probe paths pass platform match data such as `mc_ecam_ops` that can supply an init callback but reuse generic config mapping.
- ACPI quirk paths can select the 32-bit-only read/write variants.

## Risks
- ECAM resource size can silently reduce the usable bus range, so device tree or firmware ranges must be accurate.
- On 32-bit systems, missing bus add/remove sequencing can leave a bus unmapped or leaked.
- Nonstandard `bus_shift` changes address calculation; incorrect values corrupt config accesses.
- `request_resource_conflict()` failure prevents sharing an ECAM window with any already claimed memory resource.

## Test/build signals
- Build coverage should include generic ECAM hosts and ACPI quirk variants when applicable.
- Runtime signals include the `ECAM at ... for ...` log, successful config-space reads/writes, correct bus range trimming warnings, and no leaks across bus remove/free.
