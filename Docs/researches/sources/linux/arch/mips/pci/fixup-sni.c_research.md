# Research: sources/linux/arch/mips/pci/fixup-sni.c

## Purpose
Supplies board-specific PCI IRQ routing for multiple SNI RM200/RM300 and PCI tower variants. It models several hardware topologies and one special wiring workaround for the CPLUS tower.

## Important APIs/Data Structures
Exports `pcibios_map_irq` and `pcibios_plat_dev_init`. Key data structures are the routing tables `irq_tab_rm200`, `irq_tab_rm300d`, `irq_tab_rm300e`, `irq_tab_pcit`, and `irq_tab_pcit_cplus`. `is_rm300_revd` inspects a board register to distinguish an RM300 revision.

## Control Flow
`pcibios_map_irq` switches on `sni_brd_type`, then selects the proper routing table. For the CPLUS tower, slot 4 can be rewritten to slot 5 after walking up `dev->bus->self` to detect a miswired onboard bus. For RM300 MTOWER systems, the revision probe selects between the RM300D and RM200-style tables.

## Dependencies
Depends on SNI board-type globals, MMIO board registers, and IRQ numbering from board headers.

## Integration Points
Acts as the board-routing layer above the SNI config-space backends in `ops-sni.c`. Device drivers only see the resulting Linux IRQs.

## Risks
This is highly topology-specific code with several static tables and a special-case bus walk. Any mismatch in board-type detection or slot numbering causes global IRQ misrouting. The CPLUS wiring workaround is especially non-obvious and could regress if PCI hierarchy assumptions change.

## Test/Build Signals
Strong signals are successful interrupt delivery across the different SNI machine types, especially CPLUS and RM300 revision-dependent cases where the selected table materially changes routing.
