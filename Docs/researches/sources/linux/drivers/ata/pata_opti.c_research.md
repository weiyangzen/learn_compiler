# Research: sources/linux/drivers/ata/pata_opti.c
## Purpose
This file implements a PIO-only libata driver for older Opti 82C621 and 82C825 controllers. Its main value is translating libata PIO mode requests into the controller's unusual trapdoor-style register programming sequence.

## Important APIs/Data Structures
The core routines are `opti_pre_reset()`, `opti_write_reg()`, and `opti_set_piomode()`. `opti_write_reg()` is the hardware-specific primitive that unlocks configuration mode by touching taskfile-adjacent I/O space, writes a register, and relocks the device.

## Control Flow
Probe publishes a single-port `ata_port_info` with PIO capabilities and enters libata through `ata_pci_sff_init_one()`. At runtime, libata prereset checks PCI enable bits, and each PIO mode change reads the current clock strap, selects timing tables, merges shared address-setup constraints with the paired device, then runs the trapdoor programming sequence.

## Dependencies
The file depends on libata SFF helpers, PCI config access for channel enable checks, and MMIO-style access through `ap->ioaddr.cmd_addr`. It does not use DMA and therefore inherits only the simpler SFF control flow.

## Integration Points
The driver claims the Opti PCI IDs listed in its table and lets libata handle standard host bring-up and teardown. It is intended specifically for the older PIO-centric chips, while later Opti DMA hardware is handled by `pata_optidma.c`.

## Risks
The shared address-setup register means one device can force a slower setting for the other, and the trapdoor configuration path temporarily repurposes the IDE register window in a way that is easy to break if ordering changes. There is also no DMA fallback or recovery path here, so any timing misprogramming directly impacts all traffic.

## Test/Build Signals
The runtime version string and standard PCI autoload metadata are the main explicit signals. Behavior is otherwise validated indirectly by successful PIO identify and data traffic, since the file emits no per-mode diagnostics.
