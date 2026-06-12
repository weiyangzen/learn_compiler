# Research: sources/linux/drivers/usb/storage/ene_ub6250.c

## Purpose
This file implements `ums_eneub6250`, a usb-storage subdriver for ENE UB6250 card readers. It supports SD/MMC and Memory Stick media, loads device firmware blobs for initialization/read-write modes, translates a subset of SCSI commands, and maintains media-specific state and mapping data.

## Important APIs/Data Structures
The file declares firmware names for SD and MS initialization/read-write programs and advertises them with `MODULE_FIRMWARE`. `struct ene_ub6250_info` is the central private state: it contains a bounce buffer, SD/MS/SM status flags, SD/MMC capacity fields, Memory Stick library control data, card model/status fields, current SCSI status, and resume state.

Memory Stick support uses boot-block structures and `struct ms_lib_ctrl` maps, page buffers, logical-to-physical maps, and write buffers. The SCSI-facing handlers are split into SD functions such as `sd_scsi_test_unit_ready()`, `sd_scsi_read_capacity()`, `sd_scsi_read()`, `sd_scsi_write()`, and MS equivalents.

## Control Flow
`ene_ub6250_probe()` runs usb-storage probe stage one, allocates `ene_ub6250_info` plus a 512-byte buffer, installs `ene_transport`, completes probe stage two, and reads card type/status. `ene_transport()` clears residual count, initializes media if needed, then dispatches to SD or MS SCSI IRP handlers based on ready flags.

`ene_init()` reads card status and calls `ene_sd_init()` or `ene_ms_init()` if inserted media is not ready. SD/MS initialization can load binary code with `ene_load_bincode()`. SCSI IRP dispatchers handle TEST_UNIT_READY, REQUEST_SENSE, INQUIRY, MODE_SENSE, READ_CAPACITY, READ_10, and WRITE_10, setting `SrbStatus` for sense reporting.

`ene_send_scsi_cmd()` sends a bulk-only CBW, optionally transfers data by SG or direct buffer, retrieves and validates the CSW, and updates SCSI residuals from device residue.

## Dependencies
The driver depends on usb-storage bulk-only structures and helpers, SCSI opcodes, unusual-device entries, Linux firmware loading, and local transport/protocol/debug/scsiglue headers.

## Integration Points
The module registers a usb-storage subdriver with standard disconnect, suspend, pre-reset, and post-reset hooks. Resume and reset-resume clear media-ready state so later commands reinitialize hardware. The transport callback is the main SCSI/block integration point.

## Risks
This is a large stateful media driver with separate SD and MS paths, firmware-loading requirements, and logical/physical Memory Stick mapping. Missing firmware, stale media flags after resume, incorrect residue handling, or map allocation failures can cause transport errors. The probe message notes SM cards are not supported.

## Test/Build Signals
Build signals are `CONFIG_USB_STORAGE_ENE_UB6250` compilation and firmware declarations. Runtime checks should cover probe with and without inserted cards, firmware load paths, SD and MS READ_CAPACITY, READ_10/WRITE_10, REQUEST_SENSE after failures, suspend/resume reinitialization, and unsupported SM-card behavior.
