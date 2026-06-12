# Research: sources/linux/drivers/block/swim.c

## Purpose
This driver supports the original SWIM floppy controller on Macintosh hardware. It probes internal and external floppy drives, detects media geometry, reads sectors directly from controller registers, exposes each drive as a removable block device, and supports basic media-change and eject operations.

## Important APIs/Data Structures
- Hardware register layouts are modeled by `struct swim` and `struct iwm`, with helper macros for MMIO access.
- `struct floppy_state` stores drive location, media properties, current track, refcount, gendisk, tag set, and parent controller pointer.
- `struct swim_priv` holds the shared controller base address, spinlock, and per-drive state array.
- Low-level helpers such as `swim_select`, `swim_action`, `swim_readbit`, `swim_track`, `swim_read_sector`, and `setup_medium` implement direct device control.
- `swim_queue_rq` is a simple blk-mq path that only supports reads; writes are rejected.
- `swim_probe`, `swim_floppy_init`, and `swim_remove` manage driver lifecycle.

## Control Flow
Probe reserves the MMIO region, switches the device into SWIM mode, verifies the controller, allocates `swim_priv`, and scans both drive positions. `swim_floppy_init` registers the floppy major, allocates one tiny blk-mq queue per drive, and adds removable disks. On open, the driver spins up the motor, selects IBM/MFM mode, redetects media if needed, checks write protection, and updates capacity. Requests then enter `swim_queue_rq`, which grabs the controller lock and uses repeated `swim_read_sector` calls to fill the request buffer. Eject and geometry ioctls are handled synchronously under a mutex. Remove unregisters disks, ejects media, and frees resources.

## Dependencies
Depends on Macintosh VIA helpers, block-layer floppy interfaces, blk-mq, platform-device resource management, and two assembly helpers declared as `swim_read_sector_header` and `swim_read_sector_data`.

## Integration Points
The driver relies directly on `swim_asm.S` for timing-sensitive MFM decoding. It integrates with the generic block layer through removable `fdN` disks and floppy ioctls such as `FDEJECT` and `FDGETPRM`.

## Risks
The implementation is very hardware-timed and largely synchronous. It assumes a single controller lock around reads, supports no write path, and uses raw MMIO/resource handling instead of modern managed mappings. Timing or media-detection regressions are likely to show up as read failures or false geometry detection.

## Test/Build Signals
No dedicated tests exist. Build signals are successful compilation on architectures providing the Macintosh support headers and the assembly helpers. Runtime validation is the ability to detect drives, read sectors, report media changes, and eject disks.
