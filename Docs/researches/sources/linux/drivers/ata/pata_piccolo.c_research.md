# Research: sources/linux/drivers/ata/pata_piccolo.c
## Purpose
This file provides a Toshiba Piccolo-specific split from the generic ATA driver path. Its job is mainly to publish the right libata capability mask and program Toshiba-specific PCI timing registers for one exposed PATA port.

## Important APIs/Data Structures
The implementation is small and revolves around `tosh_set_piomode()`, `tosh_set_dmamode()`, `tosh_port_ops`, and `ata_tosh_init_one()`. The PIO path writes register `0x50`, while DMA and UDMA tuning are packed into PCI register `0x5C`.

## Control Flow
Probe constructs a port-info template with one real port and one dummy port, then hands the device to `ata_pci_bmdma_init_one()`. During runtime libata invokes the PIO or DMA callbacks whenever a transfer mode changes, and those callbacks directly rewrite the Toshiba timing registers without any extra controller-specific control flow.

## Dependencies
The file depends on PCI config-space access and libata's generic BMDMA support. It also inherits cable handling from `ata_cable_unknown`, so the controller does not attempt to infer 40-wire versus 80-wire media here.

## Integration Points
The PCI ID table lists the supported Piccolo variants, and the host template makes the driver appear to libata as a normal one-port BMDMA controller. The split from `ata_generic` means Toshiba-specific register writes stay isolated from the broader generic IDE path.

## Risks
The driver assumes only one active port, with the second port represented by `ata_dummy_port_info`, so any board exposing a different topology would need a different driver. The register programming also relies entirely on hardcoded timing tables, which keeps the code short but makes validation board- and device-specific.

## Test/Build Signals
Runtime behavior is mostly visible through successful negotiation up to PIO5 and UDMA2, since the file emits little explicit logging. Build integration is standard PCI module registration with conventional libata suspend and resume callbacks.
