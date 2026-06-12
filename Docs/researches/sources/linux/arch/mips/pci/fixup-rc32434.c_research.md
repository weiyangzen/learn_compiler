# Research: sources/linux/arch/mips/pci/fixup-rc32434.c

## Purpose
Provides IRQ routing and a bridge-range header fixup for RC32434-based boards.

## Important APIs/Data Structures
Exports `pcibios_map_irq` and `pcibios_plat_dev_init`. The key table is `irq_map[2][12]`, indexed by bus number and slot. `rc32434_pci_early_fixup` is registered through `DECLARE_PCI_FIXUP_HEADER`.

## Control Flow
`pcibios_map_irq` checks that the device sits on bus 0 or 1 and in a supported slot range, then returns the mapped group-4 IRQ offset. During header fixup, slot 6 on bus 0 has its prefetchable memory window disabled and its cache-line size adjusted.

## Dependencies
Depends on RC32434 IRQ constants and generic PCI config helpers. The fixup is intentionally broad and applies to any vendor/device on the targeted slot.

## Integration Points
Complements the RC32434 PCI config-space backend in `ops-rc32434.c` by supplying board-level routing and bridge quirk handling.

## Risks
The fixup is slot- and bus-specific rather than vendor-specific, so it assumes stable hardware topology. A changed board layout could make the blanket header fixup unsafe.

## Test/Build Signals
Runtime signals include correct IRQ assignment for the supported slots and stable behavior of the bridge on bus 0 slot 6 after the prefetched-memory window is disabled.
