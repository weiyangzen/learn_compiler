# Research: sources/linux/arch/powerpc/platforms/powermac/pci.c

## Purpose
This file owns PCI host-bridge setup and PCI fixups for PowerMac systems. It discovers Apple bridge variants such as Bandit, Chaos, UniNorth, U3 AGP/HT, and U4 PCIe; configures config-space access methods; builds PCI controller objects; and applies machine-specific resource, interrupt, and device enablement quirks.

## Important APIs and Data Structures
- Bridge-discovery helpers: `pmac_add_bridge`, `fixup_bus_range`, `fixup_one_level_bus_range`.
- Config access implementations: `macrisc_cfg_map_bus`, `chaos_map_bus`, plus U3/U4-specific `pci_ops` on 64-bit builds.
- Entry points: `pmac_pci_init`, `pmac_pci_irq_fixup`, `pmac_pcibios_after_init`.
- PCI enable and fixup hooks: `pmac_pci_enable_device_hook`, `pmac_pci_fixup_ohci`, `pmac_pci_fixup_cardbus`, `pmac_pci_fixup_pciata`, `fixup_k2_sata`, and `fixup_u4_pcie`.
- Shared state includes `has_uninorth`, `u3_agp`, `k2_skiplist`, and `pcibios_assign_bus_offset`.

## Control Flow
`pmac_pci_init` walks root OF children, adds classic bridges immediately, defers HT setup until AGP resources exist, and then installs root-bridge preparation hooks on PPC64 or secondary bridge/fixup logic on PPC32. Each bridge enters `pmac_add_bridge`, which allocates a `pci_controller`, selects host-bridge setup based on compatibility, processes OF ranges, fixes the bridge `bus-range`, and initializes dynamic PCI/OF nodes where relevant. After enumeration, additional hooks re-enable pre-powered-down devices when drivers claim them and power selected internal devices back down in `pmac_pcibios_after_init`.

## Dependencies
- OF PCI helpers, generic PCI core, IRQ APIs, and PowerPC bridge helpers.
- `pmac_feature` selectors are used to enable or disable internal GMAC and FireWire cells around PCI probing.
- Architecture-specific bridge support from `grackle.h`, `ppc-pci.h`, and PowerMac bridge headers.

## Integration Points
- Declared PCI fixups run automatically via `DECLARE_PCI_FIXUP_*`.
- `setup.c` declares `pmac_pci_init` in `pmac.h` for machine startup.
- Interrupt correction for the second OHare modem/Ethernet combo device is exposed through `pmac_pci_irq_fixup`.
- PPC64 root bridge preparation adjusts the OF-to-PCI mapping for U3 AGP after Linux bus renumbering.

## Risks
- The file contains many firmware workarounds: broken `bus-range` properties, disabled USB controllers missing from OF, bad OHare interrupt numbers, and incorrectly programmed U4 PCIe bridge windows.
- Power state coordination with `feature.c` is delicate; probing can fail if internal cells are not enabled at the right time.
- Config-space visibility on K2/U3 hardware is filtered through skip logic to avoid machine checks on powered-down devices.
- 32-bit and 64-bit paths differ materially, so partial testing can miss regressions.

## Test/Build Signals
- Separate logic is compiled under `CONFIG_PPC32` and `CONFIG_PPC64`, with many runtime `of_device_is_compatible(...)` branches.
- Primary runtime signals are bridge discovery logs, correct bus numbering, stable enumeration of internal GMAC/FireWire/ATA devices, and successful application of PCI fixups.
- PCI fixup declarations make this file sensitive to link/build regressions if function signatures change.
