# Research: sources/linux/drivers/scsi/ps3rom.c

## Purpose
`ps3rom.c` is the PlayStation 3 BD/DVD/CD-ROM SCSI storage driver. It registers on the PS3 system bus for ROM storage devices, wraps LV1 storage calls as SCSI command execution, and uses a 64 KiB bounce buffer for data transfer between SCSI scatterlists and the hypervisor storage interface.

## Important APIs/Data Structures
- `ps3rom_private` stores the underlying `ps3_storage_device` and the single current SCSI command.
- `lv1_atapi_cmnd_block` describes ATAPI packet commands sent through `LV1_STORAGE_SEND_ATAPI_COMMAND`.
- `enum lv1_atapi_proto` and `enum lv1_atapi_in_out` select non-data, PIO, DMA, read, and write behavior.
- `ps3rom_host_template` provides `sdev_configure`, `queuecommand`, queue limits, `can_queue = 1`, and emulated SCSI host metadata.
- Helpers include `ps3rom_atapi_request()`, `ps3rom_read_request()`, `ps3rom_write_request()`, `decode_lv1_status()`, and `ps3rom_interrupt()`.

## Control Flow
Probe validates CD frame block size, allocates the bounce buffer, sets up PS3 storage interrupt handling with `ps3stor_setup()`, allocates a SCSI host, stores `ps3rom_private`, registers the host, and scans for the single ROM device/LUN. Device configuration forces 10-byte MODE SENSE and READ/WRITE commands because 6-byte variants are unsupported.

Queuecommand records `curr_cmd` and dispatches `READ_10` and `WRITE_10` to `lv1_storage_read()`/`lv1_storage_write()` for better performance/error behavior; all other commands are packaged as ATAPI packet commands. For writes, data is copied from the SCSI SG list into the bounce buffer before submitting the hypervisor request. Submission errors immediately synthesize illegal-request sense, set `cmd->result`, clear `curr_cmd`, and call `scsi_done()`.

The interrupt handler retrieves async LV1 status, checks the tag, obtains the current command, copies read data back from the bounce buffer on success, decodes check-condition sense from LV1 status when available, builds SCSI sense, clears `curr_cmd`, and completes the command. Remove unregisters the SCSI host, tears down PS3 storage, drops the host, clears bus drvdata, and frees the bounce buffer.

## Dependencies
- PS3-specific APIs and types from `asm/lv1call.h` and `asm/ps3stor.h`.
- SCSI mid-layer command, host, device, debug, and EH headers.
- CD-ROM constants such as `CD_FRAMESIZE`, highmem/slab allocation, module registration, and scatterlist copy helpers.
- The PS3 system bus supplies match id `PS3_MATCH_ID_STOR_ROM` and module alias `PS3_MODULE_ALIAS_STOR_ROM`.

## Integration Points
- Registers as `struct ps3_system_bus_driver ps3rom` through `ps3_system_bus_driver_register()`.
- Uses `ps3stor_setup()`/`ps3stor_teardown()` for platform interrupt and storage setup.
- Integrates with SCSI via `scsi_host_alloc()`, `scsi_add_host()`, `scsi_scan_host()`, `DEF_SCSI_QCMD()`, and `scsi_done()`.
- Hypervisor integration occurs through `lv1_storage_send_device_command()`, `lv1_storage_read()`, `lv1_storage_write()`, and `lv1_storage_get_async_status()`.

## Risks
- `can_queue = 1` and a single `curr_cmd` mean concurrency assumptions are strict; overlapping commands would corrupt completion state.
- All data paths are limited by `BOUNCE_SIZE`, so `max_sectors` must remain synchronized with the bounce buffer size.
- Sense handling depends on LV1 status encoding and treats non-decodable status as host error.
- Write commands copy into the bounce buffer before submitting; stale data or incorrect length handling would affect device writes.
- Tag mismatch is logged but does not by itself stop completion of the current command.

## Test/Build Signals
- Build signals require PS3 platform headers, SCSI core, CD-ROM constants, and module alias definitions.
- Runtime bring-up signals are successful PS3 storage setup, SCSI host registration, scan of one ROM target/LUN, and interrupt-driven command completion.
- Functional signals include READ_10/WRITE_10 through LV1 storage calls, non-read/write ATAPI commands through `LV1_STORAGE_SEND_ATAPI_COMMAND`, correct bounce-buffer copy/residual handling, and REQUEST_SENSE/check-condition behavior.
