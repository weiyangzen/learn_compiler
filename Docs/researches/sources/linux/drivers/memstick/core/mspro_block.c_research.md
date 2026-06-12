# Research: sources/linux/drivers/memstick/core/mspro_block.c

## Purpose
`mspro_block.c` implements the MemoryStick PRO block device driver. It reads PRO media attributes, exposes them through sysfs, translates blk-mq requests into MemoryStick PRO read/write TPC sequences, negotiates parallel bus modes, and registers each card as an `mspblkN` disk.

## Important APIs and Data Structures
- Module parameter `major` controls block-device major registration.
- PRO attribute structures include `mspro_attribute`, `mspro_attr_entry`, `mspro_sys_info`, `mspro_mbr`, `mspro_specfile`, `mspro_devinfo`, and wrapper `mspro_sys_attr`.
- `struct mspro_block_data` tracks the card, queue, gendisk, blk-mq tag set, geometry, sysfs group, current request, selected transfer setup function, scatterlist array, segment/page cursors, interface system register, and active/eject/read-only flags.
- Sysfs show functions format raw attributes or decoded sysinfo, model name, MBR, specfile, and devinfo data.
- Protocol callbacks include `h_mspro_block_req_init()`, `h_mspro_block_default()`, `h_mspro_block_default_bad()`, `h_mspro_block_get_ro()`, `h_mspro_block_wait_for_ced()`, and `h_mspro_block_transfer_data()`.
- Block-layer entry points are `mspro_queue_rq()`, `mspro_block_issue_req()`, `mspro_block_complete_req()`, `mspro_block_stop()`, and `mspro_block_start()`.

## Control Flow
Module initialization registers a block major and then registers a memstick driver. Probe allocates `mspro_block_data`, initializes card protocol state with `mspro_block_init_card()`, creates a sysfs attribute group, and calls `mspro_block_init_disk()` to allocate the blk-mq disk.

Card initialization sets memstick register windows, waits for CED, attempts to switch from serial to 4-bit and then 8-bit modes when supported, reads write-protect status, and loads the media attribute table. Attribute loading first reads the signature page, bounds the attribute count, allocates one sysfs attribute per entry, and reads any referenced attribute pages before probe publishes sysfs.

For data I/O, `mspro_queue_rq()` accepts one request at a time. `mspro_block_issue_req()` maps the request into scatterlist segments, computes byte offset and transfer length, sets up a register-based command with `h_mspro_block_setup_cmd()`, selects read or write data command, and starts a memstick request. The transfer handler alternates between SET_CMD, GET_INT polling or auto-int consumption, BREQ-gated page transfers, and final CED completion. Completion updates the blk request with transferred bytes and either continues remaining chunks or ends the request.

## Dependencies
- Linux block layer: `register_blkdev()`, blk-mq tag sets, queue limits, gendisk, and geometry callbacks.
- Memstick core APIs and MemoryStick PRO protocol structures from `<linux/memstick.h>`.
- Kernel IDR/mutex allocation for disk numbering.
- Sysfs device attributes for decoded media metadata.
- Endian helpers for big-endian on-media attribute fields.

## Integration Points
- Matches `MEMSTICK_TYPE_PRO`, `MEMSTICK_CATEGORY_STORAGE_DUO`, and `MEMSTICK_CLASS_DUO`.
- Provides `card->check`, `card->stop`, and `card->start` callbacks after disk initialization.
- Calls host `set_param()` for interface and power changes during mode switching and recovery.
- Creates the `media_attributes` sysfs group under the memstick device.
- Disk names are `mspblk%d`; capacity comes from PRO sysinfo user block count, block size, and page size.

## Risks
- Attribute parsing trusts card-provided offsets and sizes after bounded count checks; malformed media can stress allocation and range calculations.
- Only one blk request is active; queue resource handling depends on `msb->block_req` being cleared on all completion paths.
- Interface fallback from parallel modes power-cycles the host and retries; failure can leave reduced capabilities or probe failure.
- Resume validation under `CONFIG_MEMSTICK_UNSAFE_RESUME` compares selected sysinfo attributes but otherwise resumes old block state.
- Error accounting for partial read failures computes transferred pages from current segment/page state, which is sensitive to handler state transitions.

## Test and Build Signals
- Built as the MemoryStick PRO block module when its core Kconfig/Makefile selection is enabled.
- Module init must successfully register the block major and memstick driver; module exit unregisters both and destroys the IDR.
- Runtime validation should cover PRO card probe, sysfs attribute creation, read/write I/O, write-protected cards, 4-bit and 8-bit switching, suspend/resume, and removal while queues are active.
