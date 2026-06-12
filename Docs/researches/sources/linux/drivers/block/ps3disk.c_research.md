# Research: sources/linux/drivers/block/ps3disk.c

## Purpose
Provides the PS3 hard-disk block driver on top of Sony hypervisor storage calls. It maps a PS3 storage region into a Linux block device, handles blk-mq requests through a bounce buffer, and performs a small amount of ATA identify/cache-flush management for capacity and model reporting.

## Important APIs/Data Structures
- `struct ps3disk_private`: per-device state including request serialization lock, blk-mq tag set, current in-flight request pointer, capacity, and model string.
- `ps3disk_probe()` / `ps3disk_remove()`: lifecycle entry points that bind a PS3 storage device to a gendisk and tear it down.
- `ps3disk_queue_rq()`: blk-mq submission hook.
- `ps3disk_do_request()`: request-type dispatcher for flush, read, and write.
- `ps3disk_submit_request_sg()`: translates a block request into LV1 read/write operations using the shared bounce buffer.
- `ps3disk_interrupt()`: asynchronous completion handler that checks LV1 status, copies read data back to bios, completes the request, and reruns hardware queues.
- `ps3disk_identify()`: sends ATA IDENTIFY to populate `raw_capacity` and `model`.

## Control Flow
Driver startup begins in `ps3disk_init()`, which checks for PS3 LV1 firmware support, allocates a block major, and registers a PS3 system-bus driver. When the bus matches a storage disk, `ps3disk_probe()` reserves a device index, allocates `struct ps3disk_private`, sets up a DMA-capable bounce buffer, initializes the PS3 storage backend with `ps3stor_setup()`, issues `ps3disk_identify()`, allocates a single-queue blk-mq tag set, creates a gendisk, and finally calls `device_add_disk()`.

At I/O time, blk-mq calls `ps3disk_queue_rq()`, which starts the request and serializes submission under `priv->lock`. `ps3disk_do_request()` then dispatches based on `req_op()`. Reads and writes are converted into HV sector units by `ps3disk_submit_request_sg()`: writes first gather bio segments into `dev->bounce_buf`, then `lv1_storage_write()` is issued; reads issue `lv1_storage_read()` and defer scatter back into bios until completion. Flush requests use `lv1_storage_send_device_command()` with `LV1_STORAGE_ATA_HDDOUT`.

Completion arrives through `ps3disk_interrupt()`. It fetches the async status, validates the returned tag, distinguishes block-layer requests from non-block helper commands, converts failures to `BLK_STS_IOERR`, copies data from the bounce buffer to bios on successful reads, clears `priv->req`, ends the request, and kicks blk-mq queues again.

Shutdown uses `ps3disk_remove()`: it clears the disk slot bit, deletes and frees the gendisk, frees blk-mq resources, flushes the device cache through `ps3disk_sync_cache()`, tears down PS3 storage, and releases the bounce buffer and private state.

## Dependencies
- PS3 firmware and storage interfaces from `asm/lv1call.h`, `asm/ps3stor.h`, and `asm/firmware.h`.
- Linux block layer: `blk-mq`, `gendisk`, queue limits, request iteration helpers, and block status codes.
- ATA helper constants from `<linux/ata.h>` for IDENTIFY parsing.
- PS3 system bus glue via `ps3_system_bus_driver`, `ps3_storage_device`, and bus-driver registration helpers.

## Integration Points
- Registers as `PS3_MODULE_ALIAS_STOR_DISK`, so platform discovery is entirely bus-driven.
- Relies on `ps3stor_setup()`/`ps3stor_teardown()` for interrupt hookup and generic PS3 storage command support.
- Exposes a conventional Linux block device with rotational/write-cache queue features, letting filesystems and partitioning tools treat the PS3 disk like a normal drive.
- Uses a single in-flight request pointer (`priv->req`), so blk-mq queueing is intentionally serialized to the hardware model exposed by this driver.

## Risks
- The bounce-buffer design caps transfer sizing and forces full copies for every read and write, so throughput and CPU cost are tightly coupled to `BOUNCE_SIZE`.
- `priv->req` stores only one active request; any future concurrency change would need a different completion-tracking model or the interrupt path would misassociate completions.
- `ps3disk_probe()` ignores the return value of `ps3disk_identify()`, so model/capacity reporting can degrade silently while the disk still binds.
- Error handling depends on asynchronous HV status plus tag matching; unexpected firmware behavior can leave the block layer with generic I/O failures and little recovery logic.

## Test/Build Signals
- Builds when PS3 platform support and this driver are enabled; compile-time coverage touches ATA parsing helpers and PS3 storage interfaces.
- Runtime success signals are major-number registration, probe-time capacity/model log output, and stable read/write/flush completion through `ps3disk_interrupt()`.
- Removal logs include an explicit cache-sync notice, which is a useful shutdown-path signal.
