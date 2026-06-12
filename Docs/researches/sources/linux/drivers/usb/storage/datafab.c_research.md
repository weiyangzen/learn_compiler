# Research: sources/linux/drivers/usb/storage/datafab.c

## Purpose
This file implements the `ums-datafab` usb-storage subdriver for Datafab USB CompactFlash readers and related devices. The device does not present a normal SCSI interface, so the driver fabricates enough SCSI behavior and translates read/write commands into Datafab-specific bulk commands.

## Important APIs/Data Structures
`struct datafab_info` stores total sector count, sector size, selected LUN, and simple sense fields. `datafab_bulk_read()` and `datafab_bulk_write()` wrap bulk endpoint transfers. `datafab_read_data()` and `datafab_write_data()` perform ATA-like LBA reads and writes in chunks capped at 64 KiB through a bounce buffer.

`datafab_determine_lun()` probes dual-slot readers by issuing IDENTIFY-like commands to LUN 0 and LUN 1. `datafab_id_device()` identifies media and extracts capacity from the response. `datafab_handle_mode_sense()` fabricates selected mode pages.

## Control Flow
`datafab_transport()` lazily allocates `struct datafab_info` and dispatches SCSI opcodes. INQUIRY and REQUEST_SENSE return fabricated responses. READ_CAPACITY identifies the device, fixes sector size at 512 bytes, and returns last sector plus block size. READ_10/READ_12 and WRITE_10/WRITE_12 parse block/count fields and call the bulk data helpers. TEST_UNIT_READY identifies media. MODE_SENSE_6/10 return supported fake mode pages. START_STOP is used to detect media change and can set unit-attention sense.

Probe installs `datafab_transport`, names the transport `"Datafab Bulk-Only"`, uses bulk reset, permits two LUNs, and completes usb-storage setup.

## Dependencies
The driver depends on usb-storage core transfer helpers, SCSI opcode definitions, scatterlist transfer-buffer helpers, unusual-device entries from `unusual_datafab.h`, and debug/scsiglue helpers.

## Integration Points
The main integration point is the custom transport callback under usb-storage. It supplies SCSI-visible behavior to the kernel block layer while using vendor-specific 8-byte commands and raw bulk data movement underneath.

## Risks
The code assumes ATA-style 512-byte sectors and only partially understands large addressing. Sense reporting is intentionally basic. LUN probing is heuristic and retries only a few times. Read/write operations rely on temporary bounce buffers and scatterlist copying; chunking or length mistakes can corrupt transfers. MODE_SELECT_10 is treated as an error.

## Test/Build Signals
Build coverage comes from `CONFIG_USB_STORAGE_DATAFAB`. Runtime checks should include single-slot and dual-slot LUN detection, READ_CAPACITY, TEST_UNIT_READY after media change, READ_10/WRITE_10 chunking beyond 64 KiB, REQUEST_SENSE after unsupported commands, and MODE_SENSE page handling.
