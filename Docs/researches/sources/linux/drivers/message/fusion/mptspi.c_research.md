# Research: sources/linux/drivers/message/fusion/mptspi.c

## Purpose
`mptspi.c` is the Fusion MPT parallel SCSI host driver for LSI/ATTO PCI adapters using the SPI bus type. It binds supported PCI IDs, attaches the generic MPT core, registers a SCSI host template, exposes SPI transport attributes, scans targets, and manages domain validation and negotiation for ordinary devices, RAID volumes, and RAID physical disks.

## Important APIs and Data Structures
- Module entry points are `mptspi_init()` and `mptspi_exit()`, with PCI binding through `mptspi_driver`.
- SCSI integration is through `mptspi_driver_template`, including `queuecommand`, target/device allocation, configure, destroy, and error handlers delegated to `mptscsih`.
- SPI transport integration is through `mptspi_transport_functions`, with getters/setters for offset, period, width, IU, DT, QAS, flow control, RTI, precomp, and hold-MCS.
- Per-target and per-device state uses `VirtTarget` and `VirtDevice` stored in `scsi_target->hostdata` and `scsi_device->hostdata`.
- Firmware configuration page access uses MPT config structures including `CONFIG_PAGE_SCSI_DEVICE_0`, `CONFIG_PAGE_SCSI_DEVICE_1`, `IOCPage4_t`, DMA buffers, and `mpt_config()`.
- Driver callbacks are registered with the MPT core using `mpt_register()`, `mpt_event_register()`, and `mpt_reset_register()`.

## Control Flow
Probe starts with `mpt_attach()`, verifies adapter state and initiator capability, allocates a `Scsi_Host`, sets host limits and channel layout, allocates `ScsiLookup`, attaches the SPI transport when firmware exposes SCSI device page 0, optionally issues a bus reset, and calls `scsi_scan_host()`.

Target allocation initializes negotiation defaults, maps RAID component channel 1 targets to physical disk numbers, detects channel 0 RAID volumes, seeds SPI transport limits from NVRAM or adapter defaults, and writes an initial narrow/asynchronous width. Device initialization allocates `VirtDevice`, links it to the target, blocks ULD attach for RAID physical disks, and `mptspi_sdev_configure()` initializes inquiry-dependent negotiation before calling the shared `mptscsih_sdev_configure()`.

Negotiation flows through `mptspi_setTargetNegoParms()`, `mptspi_read_parameters()`, `mptspi_getRP()`, and `mptspi_write_spi_device_pg1()`. Domain validation uses `mptspi_dv_device()`, quiescing integrated RAID physical I/O when needed and reading back/displaying the negotiated agreement. Reset and integrated RAID events schedule work to revalidate or rescan affected disks.

## Dependencies
- Linux PCI, module, workqueue, DMA, interrupt, and reboot infrastructure.
- SCSI core, SCSI mid-layer, tagged queue support, and SPI transport class.
- Fusion MPT common headers and services from `mptbase.h` and `mptscsih.h`.
- Firmware support for MPT config pages and optional integrated RAID pages.
- Build selection is not defined in this listed file; the file itself exposes normal module init/exit and PCI-driver registration.

## Integration Points
- PCI device table matches LSI Logic and ATTO 53C1030/53C1035 devices.
- SCSI sysfs/transport users can read and set SPI transfer attributes through the transport template.
- The shared Fusion MPT core supplies message frames, reset/event callbacks, hard reset handling, config operations, and SCSI command submission.
- Integrated RAID events are consumed from the MPT event path and converted into domain validation and target rescans.
- The `mpt_saf_te` module parameter can force SAF-TE processor exposure through IOC page 4 updates.

## Risks
- The file text contains apparent syntactic corruption: a duplicate `dma_addr_t spi_dev_pg0_dma;`, a stray `*/` in `mptspi_setTargetNegoParms()`, and an extra `};` after the PCI ID table. In this tree those are direct build risks.
- Several asynchronous work paths dereference host, adapter, and target private data after scheduling, so teardown ordering and reference lifetime are important.
- `mptspi_writeIOCPage4()` increments `ActiveSEP` without an obvious bounds check against `MaxSEP`.
- Negotiation state combines firmware pages, NVRAM, SCSI inquiry fields, and global `noQas`; a wrong transition can degrade all targets on the bus.
- RAID physical disk handling rewrites target IDs and channels, making off-by-channel errors likely if new paths bypass the helper logic.

## Test and Build Signals
- Compile coverage requires a configuration that includes the Fusion MPT SPI driver and the shared MPT support objects referenced by this file.
- Boot/probe validation should confirm PCI bind, `scsi_add_host()`, scan output, and SPI transport attributes.
- Functional tests should exercise ordinary SPI disks, SAF-TE processor devices, channel 0 RAID volumes, channel 1 physical disks, reset recovery, suspend/resume, and integrated RAID domain-validation events.
- The apparent syntax issues in the listed source should be caught by even a targeted `drivers/message/fusion/mptspi.o` build.
