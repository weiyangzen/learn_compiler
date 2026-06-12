# Research: sources/linux/drivers/ata/acard-ahci.c

## Purpose
This file implements libata support for the ACard ATP8620 AHCI variant. It adapts generic AHCI/libahci infrastructure to controller-specific DMA scatter-gather, received-FIS sizing, port startup, and suspend/resume behavior.

## Important APIs/Data Structures
- Driver identity: `DRV_NAME`, `DRV_VERSION`, PCI device table `acard_ahci_pci_tbl`, and `acard_ahci_pci_driver`.
- Controller-specific SG element: `struct acard_sg`, with controller-required end-of-table semantics.
- Port ops: `acard_ops`, overriding `qc_prep`, `qc_fill_rtf`, and `port_start` while inheriting from `ahci_ops`.
- Probe/runtime functions: `acard_ahci_init_one`, `acard_ahci_port_start`, `acard_ahci_qc_prep`, `acard_ahci_qc_fill_rtf`, `acard_ahci_fill_sg`, `acard_ahci_pci_print_info`, plus optional PM hooks.

## Control Flow
PCI probing enters through `acard_ahci_init_one()`. It enables the device, claims PCI regions, allocates `ahci_host_priv`, maps AHCI BAR 5, saves the controller’s initial config, derives libata flags from AHCI capabilities, computes the port count from both `cap` and `port_map`, allocates the ATA host, configures DMA addressing, resets and initializes the AHCI controller, prints controller class info, sets bus mastering, and activates the host through `ahci_host_activate()`.

At I/O time, `acard_ahci_qc_prep()` builds the command FIS, copies ATAPI CDB data when needed, populates the controller-specific scatter-gather table through `acard_ahci_fill_sg()`, and fills the command slot without programming a PRD count because the hardware format differs from standard AHCI. `acard_ahci_qc_fill_rtf()` extracts taskfile results from either the PIO Setup FIS or D2H Register FIS depending on command type. `acard_ahci_port_start()` allocates a coherent DMA region, lays out the command slot area, received-FIS area, and command table, optionally enabling FBS support, and resumes the port engine. Suspend/resume hooks mostly defer to shared ata/ahci helpers after disabling interrupts on sleep transitions and reinitializing the controller on resume from suspend.

## Dependencies
- PCI, PM, DMA, and SCSI host infrastructure.
- libata core and AHCI helper interfaces from `<linux/libata.h>` and local `ahci.h`.
- Kconfig/Makefile selection via `CONFIG_SATA_ACARD_AHCI`.

## Integration Points
- Registered as a standard PCI libata host driver with one supported PCI id (`ARTOP 0x000d`).
- Reuses most generic AHCI behavior through inherited `ahci_ops`, shared host templates, and libahci controller helpers.
- Build integration comes from `drivers/ata/Kconfig` and `drivers/ata/Makefile`.

## Risks
- Hardware-specific SG layout rules are easy to get wrong; the controller requires an EOT bit and segment-size limits, and the code assumes libata has already shaped SG segments compatibly.
- FIS parsing differs for successful PIO data-in commands, so incorrect protocol classification would produce stale taskfile status.
- Probe logic relies on several generic AHCI capability interpretations (`cap`, `port_map`, FBS support) that may behave differently on unusual firmware.

## Test/Build Signals
- Build is gated by `CONFIG_SATA_ACARD_AHCI` and links against `libahci.o`.
- Runtime validation is mostly through PCI probe success, libata logging, and successful command execution; no dedicated tests are listed in the provided sources.
