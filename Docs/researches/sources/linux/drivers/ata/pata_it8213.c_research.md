# Research: sources/linux/drivers/ata/pata_it8213.c

## Purpose
- Supports the ITE IT8213 single-port PATA controller, which the file describes as Intel ICH-like for timing purposes.
- Encodes IT8213-specific PCI timing rules, cable detection, and pre-reset enable-bit filtering on top of generic libata PCI BMDMA helpers.

## Important APIs and Data Structures
- `it8213_pre_reset()` filters out disabled ports before standard reset handling.
- `it8213_cable_detect()` reads controller-specific cable state from PCI config register `0x42`.
- `it8213_set_piomode()` and `it8213_set_dmamode()` program PIO, MWDMA, and UDMA timing/state bits in IT8213 PCI config space using ICH/PIIX-style rules.
- `it8213_ops` is the single port-op table layered over `ata_bmdma_port_ops`.

## Control Flow
- PCI probe reaches `it8213_init_one()`, which supplies a one-real-port plus one-dummy-port `ata_port_info` array to `ata_pci_bmdma_init_one()`.
- During reset, `it8213_pre_reset()` checks the enable bit and then defers to `ata_sff_prereset()`.
- PIO mode setup calculates the right `TIME`, `IE`, `PPE`, and `SITRE` bits and writes master/slave timing bytes into different PCI config locations depending on device number.
- DMA mode setup distinguishes UDMA from MWDMA. UDMA paths program enable bits, timing slots, and clock selection, while MWDMA paths reuse PIO-derived timing rules and toggle DMA-only control bits.

## Dependencies
- Depends on PCI config-space access, libata BMDMA helpers, and ATA timing/IORDY helpers.
- Uses standard libata PCI remove/suspend/resume flows without additional device-specific PM code.

## Integration Points
- Integrates with libata through `ATA_BMDMA_SHT(DRV_NAME)` and `ata_pci_bmdma_init_one()`.
- Integrates with the PCI layer through a conventional `pci_driver` and `pci_device_id` table for the ITE device.

## Risks
- The driver encodes controller behavior by analogy to Intel PIIX/ICH rules; any undocumented divergence in clone behavior can break timing setup.
- There is only one real port, but the init path exposes that through a mixed real/dummy port array, so assumptions about port count matter.
- PCI config bit packing is dense and device-number dependent, especially for slave timing and UDMA clock selection.

## Test/Build Signals
- Build coverage is mostly compilation of the mode-programming logic and successful registration through `module_pci_driver`.
- Runtime signals include version logging, cable detection, and successful PIO/UDMA negotiation across the single exposed port.
- There are no dedicated tests in this file; PM validation relies on generic libata PCI suspend/resume paths.
