# Research: sources/linux/drivers/block/amiflop.c

## Purpose
This file implements the Amiga floppy block driver. It manages low-level floppy controller and CIA hardware, encodes and decodes both Amiga and MS-DOS MFM track formats, caches whole tracks in memory, exposes two logical disk layouts per drive, and integrates the result with the block layer via `blk-mq`.

## Important APIs/Data Structures
- Hardware/control helpers: `get_fdc`, `rel_fdc`, `fd_select`, `fd_deselect`, `fd_motor_on`, `fd_calibrate`, `fd_seek`, `raw_read`, `raw_write`.
- Format-specific codec paths:
  - Amiga: `amiga_read`, `amiga_write`, `putsec`, `decode`, `encode_block`.
  - MS-DOS: `dos_read`, `dos_write`, `ms_putsec`, `dos_crc`, `dos_encode_block`, `dos_decode`.
- Block-layer entry points: `amiflop_queue_rq`, `floppy_open`, `floppy_release`, `fd_ioctl`, `fd_getgeo`, `amiga_check_events`.
- Probe/registration: `fd_probe_drives`, `amiga_floppy_probe`, `amiga_floppy_init`.
- Core per-drive state: `struct amiga_floppy_struct`, holding drive type, current format, cached track, dirty flag, `gendisk` pointers, and tag set.

## Control Flow
- Module init registers a platform driver, whose probe allocates the global raw chip-memory buffer, requests DMA/timer IRQs, probes available drives, initializes timers and decode tables, enables disk DMA, and leaves the controller ready.
- Each physical drive can expose two logical disks: native Amiga layout and MS-DOS layout. `floppy_open()` selects the matching `fd_data_type`, checks aliasing, media change, and write protection, then computes capacity from drive geometry and format.
- Requests arrive through `amiflop_queue_rq()`, which serializes access with `amiflop_lock`, starts the request, and repeatedly processes current request segments via `amiflop_rw_cur_segment()`.
- Segment handling maps block numbers to track/sector, calls `get_track()` to ensure the current track buffer is populated, then either copies 512-byte sectors out of the buffer or updates the buffer and schedules a delayed track flush.
- Track reads use `fd_seek()` plus `raw_read()` followed by either `amiga_read()` or `dos_read()` to decode raw MFM into the cached track buffer.
- Writes are deferred: modified track buffers set `dirty`, a short timer fires `flush_track_callback()`, and the callback encodes the full track then starts DMA with `raw_write()`. `post_write()` completes the write cleanup after the required delay.
- IOCTL paths support formatting, geometry queries, explicit flush, and a raw-track debug dump.

## Dependencies
- Amiga-specific hardware headers and IRQ numbers.
- Linux block layer, `blk-mq`, timers, completions, and platform-driver APIs.
- Global raw DMA/chip memory allocation via `amiga_chip_alloc`.

## Integration Points
- Enabled by `CONFIG_AMIGA_FLOPPY` and compiled via `drivers/block/Makefile`.
- Registers block major `FLOPPY_MAJOR` and exposes disk names like `fd0` and `fd0_msdos`.
- Shares controller hardware across up to four drives, so all per-drive logic ultimately coordinates through the same low-level semaphore and timers.

## Risks
- The driver is highly stateful and uses many globals because all drives share one controller and one raw DMA path; race avoidance is explicit but fragile.
- Writes are cached at whole-track granularity and flushed later, so media removal or power loss during the delay window can drop data.
- The code mixes process context, IRQ callbacks, timers, and controller ownership rules; regressions here are likely timing-sensitive and hard to test without real hardware.
- The format codec paths are bespoke and large, especially the DOS CRC/encoding logic, making correctness maintenance difficult.

## Test/Build Signals
- Build gated by `CONFIG_AMIGA_FLOPPY`.
- Probe logs identify discovered drives and memory/IRQ allocation failures.
- Runtime correctness shows up as successful media-change detection, readable native and DOS-formatted disks, functioning formatting ioctls, and absence of repeated `MFM_*` decode errors or controller calibration failures.
