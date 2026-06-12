# Research: sources/linux/drivers/ata/pata_optidma.c
## Purpose
This driver handles later Opti Firestar-family controllers that add MWDMA support and, on some board combinations, UDMA support. It extends the older Opti timing model with DMA programming, clock detection, and a Firestar Plus-specific UDMA path.

## Important APIs/Data Structures
Important entry points are `optidma_pre_reset()`, `optidma_unlock()`, `optidma_lock()`, `optidma_mode_setup()`, `optiplus_mode_setup()`, `optidma_set_mode()`, and `optiplus_with_udma()`. A file-scoped `pci_clock` variable caches whether the controller is running from a 33 MHz or 25 MHz PCI clock.

## Control Flow
Probe enables the device, performs legacy-port reads at `0x1F1/0x1F5` to determine the clock, optionally upgrades the port info if `optiplus_with_udma()` confirms a compatible board design, and registers the host with `ata_pci_bmdma_init_one()`. During operation libata calls the PIO and DMA wrappers, which funnel into a common register programming sequence and then `optidma_set_mode()` finalizes the extra PCI config nibble in register `0x43`.

## Dependencies
The file depends on PCI config space, legacy I/O port access, libata BMDMA helpers, and controller-specific shadow register semantics. UDMA support additionally depends on probing a companion PCI function and board-level chipset registers outside the ATA function itself.

## Integration Points
It binds the Opti `0xD568` controller and chooses between `optidma_port_ops` and `optiplus_port_ops` based on runtime board detection. The libata-visible capabilities differ depending on whether the board can sustain the extra UDMA logic.

## Risks
`pci_clock` is global state, so multiple controllers with different clocks would share one cached value. The programming sequence explicitly notes that IDE registers vanish while configuration mode is unlocked, and the UDMA enablement path depends on external chipset conditions that are only partially visible from this function, so board-specific regressions are possible.

## Test/Build Signals
The driver prints its version once and uses standard libata PM callbacks. UDMA support is only exposed when `optiplus_with_udma()` succeeds, so the negotiated mode mask at runtime is the main observable signal that the advanced path is active.
