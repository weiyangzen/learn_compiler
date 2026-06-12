# Research: sources/linux/arch/powerpc/platforms/pseries/pci.c

## Purpose
This file provides pseries-specific PCI fixups and SR-IOV support. It configures PE-number mappings for VFs through RTAS, performs legacy region reservation/final fixups, applies an IDE controller quirk, and populates root-bus link-speed information from firmware properties.

## Important APIs/Data Structures
- `struct pe_map_bar_entry`: RTAS exchange structure for VF BAR, RID, and returned PE number.
- `pseries_associate_pes()` and `pseries_send_map_pe()`: build the VF map request and call `RTAS_FN_IBM_OPEN_SRIOV_MAP_PE_NUMBER`.
- `pSeries_final_fixup()`: pseries late PCI hook that requests ISA regions, emits EEH state, and wires SR-IOV callbacks into `ppc_md`.
- `pseries_root_bridge_prepare()`: bridge-release setup plus PCIe speed-stat import from OF properties.

## Control Flow
At boot, `pSeries_final_fixup()` runs from the machine descriptor and applies platform-wide PCI finalization. On SR-IOV enable, `pseries_pcibios_sriov_enable()` allocates VF `pci_dn` state, allocates `pe_num_map`, populates the RTAS request array, submits it, stores returned PE numbers, and disables VF autoprobe on success. Disable reverses those allocations. For host bridges, `pseries_root_bridge_prepare()` is called during root-bus setup to attach the deferred-controller free callback and import `ibm,pcie-link-speed-stats`.

## Dependencies
It depends on RTAS, EEH, OF-backed `pci_dn` data, SR-IOV core helpers, and the pseries machine descriptor hooks. Resource reservation uses generic Linux I/O resource APIs.

## Integration Points
The main integration points are `ppc_md.pcibios_sriov_enable/disable`, root bridge preparation through the PCI core, and `pci_dn` / EEH infrastructure used elsewhere in pseries PCI code. Link-speed values become visible via generic PCI bus-speed fields rather than a pseries-specific interface.

## Risks
The RTAS exchange copies a fixed `RTAS_DATA_BUF_SIZE` regardless of `num_vfs`, so the PE-map array sizing assumptions must stay aligned with the firmware buffer limit. PE association errors leave SR-IOV partially prepared until cleanup paths run. The Winbond quirk is intentionally broad and could surprise unusual hardware that matches the same IDs on pseries.

## Test/Build Signals
Compile-time gating is mostly `CONFIG_PCI_IOV`. Runtime signals are device logs on PE-association failures, generic EEH visibility through `eeh_show_enabled()`, and PCI bus speed values populated from firmware. Practical validation requires PHYP SR-IOV devices and root bridges carrying the expected OF properties.
