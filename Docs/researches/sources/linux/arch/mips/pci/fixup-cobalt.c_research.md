# Research: sources/linux/arch/mips/pci/fixup-cobalt.c

## Purpose
Implements board-specific PCI quirks and IRQ routing for Cobalt Qube/Raq systems. It fixes host-bridge class codes, tunes VIA IDE and Galileo bridge registers, detects board ID, and chooses per-board IRQ tables.

## Important APIs/Data Structures
Key entry points are `pcibios_map_irq`, `pcibios_plat_dev_init`, and several `DECLARE_PCI_FIXUP_*` hooks. Important state includes the global `cobalt_board_id` and the `irq_tab_qube1`, `irq_tab_cobalt`, and `irq_tab_raq2` routing tables. Fixup functions use PCI config helpers and GT64111 register macros.

## Control Flow
Early enumeration runs `qube_raq_galileo_early_fixup` to rewrite an incorrect host-bridge class code. Header fixups then tune VIA IDE settings, adjust Galileo latency/retry behavior, and read the VIA board-ID register into `cobalt_board_id`. Later, `pcibios_map_irq` selects one of three slot-to-IRQ tables based on that board ID.

## Dependencies
Depends on generic PCI config helpers, Galileo/GT64120 MMIO macros, Cobalt board constants, and IRQ definitions from board headers.

## Integration Points
This file is the platform glue between generic PCI probing and the unusual Cobalt firmware/hardware defaults. It integrates with the PCI fixup framework and with board-specific interrupt numbering used by device drivers after enumeration.

## Risks
Many settings are fragile hardware workarounds, especially the Galileo retry/timeout handling and the assumption that the VIA board ID register is readable. A wrong board ID or changed slot wiring would cause misrouted interrupts. The code also mixes direct chipset register programming with PCI fixups, so ordering matters.

## Test/Build Signals
Build signals are compilation with Cobalt support enabled. Runtime signals include kernel logs showing the bridge class fix and board ID, successful IDE enablement, and correct IRQ assignment for onboard Ethernet, SCSI, and PCI slot devices on Qube/Raq variants.
