# Research: sources/linux/drivers/usb/storage/alauda.c

## Purpose
This file implements the `ums-alauda` USB storage subdriver for RATOC/Olympus/Fujifilm Alauda-based xD and SmartMedia readers. The hardware exposes a vendor-specific command set, so the driver translates selected SCSI disk commands into Alauda control and bulk commands and manages NAND-style logical-to-physical block mapping.

## Important APIs/Data Structures
`struct alauda_media_info` stores capacity, page/block/zone geometry, shifts/masks, and per-zone LBA-to-PBA and PBA-to-LBA maps. `struct alauda_info` stores two media slots, a write endpoint, sense fields, and a media-initialized flag. `alauda_card_ids[]` maps media signature IDs to NAND geometry.

The file defines control opcodes for media status, media-change acknowledgement, and media signature. Bulk opcodes cover redundancy data, block read, block erase, block write, secondary status, and media reset. ECC helpers use precomputed `parity` and `ecc2` tables.

## Control Flow
`init_alauda()` allocates driver private data, initializes ECC tables, registers a destructor, and records the write endpoint. `alauda_transport()` handles INQUIRY, TEST_UNIT_READY, READ_CAPACITY, READ_10, WRITE_10, REQUEST_SENSE, and ALLOW_MEDIUM_REMOVAL; unsupported commands set illegal-request sense.

Media access starts with `alauda_check_media()`, which detects no media, media change, and first initialization. `alauda_init_media()` waits for readiness, acknowledges change, reads media signature, derives geometry, allocates zone map arrays, and resets media. Mapping is lazy: `alauda_ensure_map_for_zone()` calls `alauda_read_map()` to parse redundancy data for all physical blocks in a zone.

Reads map logical pages to PBAs and copy data into the SCSI transfer buffer. Writes allocate a new spare PBA, preserve old page data when needed, recompute redundancy ECC, write the new block, update maps, and erase the old PBA.

## Dependencies
The driver depends on USB storage core APIs, SCSI command definitions, unusual-device tables included by name, `scsiglue` helpers, USB bulk/control transfer helpers, and `debug.h`.

## Integration Points
`alauda_probe()` calls `usb_stor_probe1()`, installs `alauda_transport`, names the transport `"Alauda Control/Bulk"`, sets bulk reset, allows two LUNs, and finishes with `usb_stor_probe2()`. The USB driver uses standard usb-storage disconnect, suspend, resume, and reset hooks.

## Risks
The logical mapping layer is complex and media-format-specific. Corrupt redundancy data, duplicate LBAs, bad parity, no spare PBA, or ECC mismatch can produce data loss or transport errors. Media-change handling intentionally returns failure with unit-attention sense after reinitializing. The driver assumes slot LUN values select the correct port.

## Test/Build Signals
Build signals are `CONFIG_USB_STORAGE_ALAUDA` module compilation and namespace import. Runtime signals include media insertion/removal, READ_CAPACITY geometry, READ_10/WRITE_10 across zone boundaries, unwritten-block zero reads, spare-block remapping, REQUEST_SENSE after media change, and both xD and SmartMedia LUN behavior.
