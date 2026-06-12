# Research: sources/linux/drivers/ata/pata_efar.c

## Purpose
`pata_efar.c` supports an EFAR controller described as a PIIX4 clone with UDMA66 support. It reuses the Intel-style timing model but changes cable detection and UDMA register layout, providing a conventional libata PCI BMDMA front end with clone-specific register programming.

## Important APIs and data structures
- `efar_pre_reset()` checks port-enable bits in PCI config bytes `0x41` and `0x43`.
- `efar_cable_detect()` reads a controller-specific cable bit from config byte `0x47`.
- `efar_set_piomode()` writes Intel-like master/slave PIO timing and disables UDMA for the device.
- `efar_set_dmamode()` either writes the widened UDMA mode field or derives MWDMA timing from a matching PIO mode and control bits.
- `efar_lock` serializes config-space writes across channels.
- `efar_ops` inherits `ata_bmdma_port_ops` and plugs the clone-specific timing/reset/cable handlers.

## Control flow
1. Probe enables the PCI function, builds one shared `ata_port_info`, and registers both ports through `ata_pci_bmdma_init_one()`.
2. Reset first validates port enable bits with `efar_pre_reset()`.
3. PIO mode setup programs master/slave timing registers, ensures SITRE is enabled, and clears the device's UDMA-enable bit.
4. DMA mode setup either fills the widened UDMA nibble field or configures MWDMA through PIO-compatible timing and control bits.
5. Suspend/resume are inherited from generic ATA PCI helpers.

## Dependencies
The source depends on PCI config-space programming, libata timing constants, and standard BMDMA host registration. It also uses `ata_pio_need_iordy()` and ATAPI/ATA class checks to decide control-bit policy.

## Integration points
Integration is essentially Intel-PIIX-shaped from libata's perspective, but with EFAR-specific cable detect and UDMA register handling. Generic PCI PM and BMDMA interrupt handling are reused unchanged.

## Risks
Because the controller is only “very similar” to Intel PIIX, correctness depends on the clone assumptions holding for all timing and control-bit semantics. The file treats MWDMA as derived from PIO timing and has careful master/slave handling, so mistakes in those conversions could silently affect transfers.

## Test/build signals
Build signals are minimal and conventional. There are no self-tests. The best runtime checks are port-enable filtering, cable detect behavior, and switching between MWDMA and UDMA on master and slave devices without corrupting shared timing fields.
