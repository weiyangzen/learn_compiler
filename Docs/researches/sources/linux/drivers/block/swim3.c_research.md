# Research: sources/linux/drivers/block/swim3.c

## Purpose
This driver supports the Power Macintosh SWIM3 floppy controller. It manages MMIO registers and DBDMA, implements a state machine for seek/scan/transfer/eject operations, exposes up to two floppy drives as removable block devices, and copes with media-bay hardware constraints.

## Important APIs/Data Structures
- `struct swim3` models the controller registers; `struct floppy_state` holds the entire per-drive runtime state including current cylinder, target request geometry, DBDMA command list, timers, interrupts, request pointer, and blk-mq tag set.
- `enum swim_state` drives the controller state machine: `idle`, `locating`, `seeking`, `settling`, `do_transfer`, `jogging`, `available`, `revalidating`, and `ejecting`.
- `swim3_queue_rq` accepts one request at a time per drive and seeds the state machine.
- `act` is the core state-transition engine, invoking `scan_track`, `seek_track`, or `setup_transfer` depending on current state.
- `scan_timeout`, `seek_timeout`, `settle_timeout`, `xfer_timeout`, and `swim3_interrupt` handle all asynchronous progress and failure paths.
- `swim3_add_device` and `swim3_attach` set up resources, interrupts, MMIO mappings, block devices, and media-bay integration.

## Control Flow
Driver attach registers the floppy major on first device, allocates a blk-mq disk, then maps controller and DMA resources, requests interrupts, and initializes per-drive state. On open, the drive is spun up and put into MFM mode; revalidation and write-protect checks happen before use. A request enters `swim3_queue_rq`, which computes cylinder/head/sector targets and sets state to `do_transfer`. `act` and the interrupt/timer handlers then move through locate, seek, settle, and DMA transfer phases until the request completes or retries are exhausted. Eject, revalidate, and release paths serialize through `swim3_mutex` and `grab_drive`/`release_drive`.

## Dependencies
Depends on PowerMac-specific MacIO, Media Bay, PMAC feature, DBDMA, and OF device-tree APIs, plus the generic block layer, timers, IRQs, and wait queues.

## Integration Points
Integrates with the MacIO bus via `macio_driver`, with optional media-bay callbacks, and with the Linux floppy/block ABI (`fdN`, `FDEJECT`, media-change events). DBDMA hardware is central to the transfer path.

## Risks
This is a classic interrupt-driven state machine with multiple timeout paths, so races between timers, IRQs, and request teardown are the dominant risk. The code only allows one live request per drive and relies on precise controller semantics and DMA residue checks. Media-bay hotplug adds another edge surface because device presence can disappear between open and request execution.

## Test/Build Signals
There are no unit tests. Build signals are architecture-specific compilation success on PowerMac configurations. Runtime confidence comes from successful drive attach, open/revalidate/eject behavior, and stable interrupt-driven transfers without timeout or DMA residue errors.
