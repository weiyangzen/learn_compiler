# Research: sources/linux/arch/mips/pci/fixup-ip32.c

## Purpose
Implements slot/pin to IRQ mapping for SGI IP32 (O2) systems attached through the MACE bridge.

## Important APIs/Data Structures
Exports `pcibios_map_irq` and `pcibios_plat_dev_init`. The core data structure is `irq_tab_mace`, a slot-by-pin routing table covering the onboard SCSI controllers and the expansion slots.

## Control Flow
There is no active fixup logic. During device setup the PCI core calls `pcibios_map_irq`, which indexes `irq_tab_mace[slot][pin]` and returns the matching MACE interrupt number. Platform device init is a no-op.

## Dependencies
Depends on IP32/MACE interrupt constants from `<asm/ip32/ip32_ints.h>` and on the platform’s fixed slot numbering.

## Integration Points
Works with the IP32 host-controller backend in the same subtree. It provides the platform IRQ mapping layer once devices have been enumerated.

## Risks
The implementation assumes the documented slot topology and does no validation on `slot` or `pin`. Incorrect numbering from the host-controller side would index the static table incorrectly.

## Test/Build Signals
Runtime validation is successful interrupt delivery for onboard AIC7xxx devices and cards inserted into the expansion slot with the expected INTx swizzle.
