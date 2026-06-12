# Research: sources/linux/drivers/scsi/ips.h

## Purpose

`ips.h` is the private contract header for the Adaptec/IBM ServeRAID SCSI driver. It defines controller register offsets, command opcodes, device and adapter identifiers, firmware packet layouts, SCSI response layouts, scatter-gather formats, host-adapter state, SCB state, pass-through ioctl structures, and driver version/compatibility metadata used by the implementation file.

## Important APIs and Data Structures

The header exposes helper macros such as `IPS_HA`, `IPS_COMMAND_ID`, adapter-family tests (`IPS_IS_TROMBONE`, `IPS_IS_CLARINET`, `IPS_IS_MORPHEUS`, `IPS_IS_MARCO`), access-mode selection (`IPS_USE_I2O_DELIVER`, `IPS_USE_MEMIO`), enhanced scatter-gather selection, and `IPS_PRINTK`. It also declares the SCSI host callbacks `ips_biosparam` and `ips_sdev_configure`.

The firmware command union `IPS_HOST_COMMAND` contains the on-wire command variants for basic I/O, logical-drive info, ioctl, DCDB, configuration sync, flush cache, status, NVRAM, FFDC, flash firmware/BIOS, version query, and reset. `IPS_STATUS`, `IPS_ADAPTER`, `IPS_LD_INFO`, `IPS_ENQ`, `IPS_CONF`, `IPS_NVRAM_P5`, `IPS_VERSION_DATA`, and `IPS_SUBSYS` describe firmware status queues and inquiry/configuration buffers.

Driver-private state centers on `ips_ha_t`, which stores PCI/MMIO/PIO addressing, adapter limits, DMA-backed firmware buffers, SCB queues, ioctl/flash buffers, BIOS/version data, hardware function pointers, PCI device pointer, reset/active flags, and compatibility state. Per-command state lives in `ips_scb_t`; pass-through compatibility state lives in `ips_scb_pt_t` and `ips_passthru_t`.

## Control Flow

This file does not implement runtime control flow, but it shapes it. The implementation selects register-delivery paths through the adapter-family macros, allocates SCBs sized around `IPS_MAX_CMDS`, posts one of the `IPS_HOST_COMMAND` formats, reads `IPS_STATUS` entries from the adapter status queue, and updates the queue objects declared here.

Normal logical I/O uses `IPS_IO_CMD` plus either `IPS_STD_SG_LIST` or `IPS_ENH_SG_LIST`, selected by host flags and adapter family. Management and discovery paths use the logical-drive, enquiry, configuration, NVRAM, version, reset, FFDC, and flash command structures. Direct SCSI device commands are represented by `IPS_DCDB_TABLE` and the tape-oriented extended DCDB variant.

## Dependencies

The header depends on Linux kernel SCSI, PCI, DMA, I/O, NMI watchdog, user-copy, and time types through included headers and embedded fields such as `struct scsi_cmnd`, `struct scsi_device`, `struct gendisk`, `struct queue_limits`, `struct pci_dev`, `dma_addr_t`, `time64_t`, and `__iomem`.

Hardware dependencies are encoded as constants for ServeRAID/Copperhead/Morpheus/Marco register maps, interrupt/status bits, command opcodes, adapter revisions, PCI vendor/device/subdevice IDs, queue sizes, geometry, firmware image handling, DCDB flags, and firmware version/compatibility IDs.

## Integration Points

The SCSI mid-layer integrates through the declared host callbacks, SCSI inquiry/capacity/request-sense/mode-page data layouts, and command state embedded in `ips_scb_t`. PCI integration uses the vendor, device, subdevice, and revision constants plus `ips_ha_t.pcidev`.

Firmware integration is the main role of the header: every firmware command and DMA buffer format is laid out here. User-space management integration is represented by the `IPS_COPP*`, `IPS_NUMCTRLS`, and `IPS_CTRLINFO` ioctl command values plus the pass-through command objects.

## Risks

The structures model firmware-visible layouts but most are not explicitly marked packed, so field ordering, natural alignment, and compiler assumptions matter. Several fields are fixed-width firmware addresses or legacy 32-bit bus addresses, while host fields use `dma_addr_t`, making 64-bit DMA handling dependent on the enhanced scatter-gather and command delivery paths.

The header carries compatibility fields such as `old_data_busaddr` and the generated version block after the include guard. That post-guard version section can be included more than once if the file is included repeatedly, so consumers must avoid creating conflicting objects from the compatibility-table macro.

Queue and command limits are fixed by macros such as `IPS_MAX_CMDS`, `IPS_MAX_SG`, `IPS_MAX_LD`, `IPS_MAX_CHANNELS`, and `IPS_MAX_TARGETS`. Any implementation path that trusts firmware data beyond these limits risks corrupting driver-private arrays.

## Test and Build Signals

Build validation should catch missing kernel type declarations, callback prototype mismatches, duplicate compatibility-table definitions, and bad assumptions around `__iomem` or `dma_addr_t`. The header must compile with the corresponding ServeRAID driver implementation and the SCSI mid-layer headers.

Runtime signals are indirect: successful adapter probe, correct selection of I2O/MMIO/enhanced-SG paths, valid logical-drive discovery, working DCDB/pass-through commands, correct status queue processing, and version/compatibility reporting all depend on the definitions in this header matching firmware expectations.
