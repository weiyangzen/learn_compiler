# Research: sources/linux/drivers/ata/pata_cs5530.c

## Purpose
`pata_cs5530.c` drives the Cyrix/NS/AMD CS5530 IDE function, including chipset-wide setup across related PCI functions and a runtime workaround for the controller's shared MWDMA/UDMA mode bit. It also contains a platform quirk for the Palmax docking connector.

## Important APIs and data structures
- `cs5530_port_base()` derives the controller's timing-register window from the BMDMA BAR.
- `cs5530_set_piomode()` and `cs5530_set_dmamode()` write timing words directly into MMIO registers behind the controller.
- `cs5530_qc_issue()` detects device switches where one device uses MWDMA and the other UDMA, and reloads DMA mode bits before issuing the command.
- `cs5530_init_chip()` searches the PCI bus for related MASTER and LEGACY functions and programs cache line, MWI, burst size, and internal X-bus settings.
- `palmax_dmi_table` and `cs5530_is_palmax()` suppress DMA capability on the docking connector.

## Control flow
1. Probe enables the IDE function and runs `cs5530_init_chip()`, which configures companion PCI functions outside the probed device itself.
2. If the system matches the Palmax DMI quirk, the secondary port uses a reduced `ata_port_info` with no DMA masks.
3. Libata registration uses `ata_pci_bmdma_init_one()` with normal BMDMA hooks and custom mode/qc behavior.
4. Runtime PIO and DMA setup program MMIO timing registers and remember the last DMA-configured device in `ap->private_data`.
5. `cs5530_qc_issue()` reloads DMA timing when commands switch between devices that require different MWDMA versus UDMA configuration.

## Dependencies
The source depends on PCI device enumeration beyond the target IDE function, DMI matching, libata BMDMA helpers, and MMIO access to a controller-specific timing block.

## Integration points
This driver integrates not only with the probed IDE function but also with other CS5530 PCI functions that must be configured for stable DMA. It uses generic PM resume plus a custom reinit routine that reruns the chipset setup.

## Risks
The cross-function chipset initialization is the primary risk: if related PCI functions are missing or enumerated unexpectedly, probe fails. Runtime device switching is another sensitive area because one shared mode bit forces `qc_issue()` to detect mixed MWDMA/UDMA channels correctly. The Palmax quirk also shows that not all downstream connectors support the full advertised capability.

## Test/build signals
Signals include explicit error logs when companion PCI functions cannot be found and a visible Palmax info message. There are no in-file tests. Validation should include mixed master/slave DMA modes, probe on systems with all companion functions present, and resume reinitialization.
