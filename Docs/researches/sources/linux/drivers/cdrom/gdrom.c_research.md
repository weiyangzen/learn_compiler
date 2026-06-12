# Research: sources/linux/drivers/cdrom/gdrom.c

## Purpose
This file implements the Sega Dreamcast GD-ROM block and CD-ROM driver as a platform driver. It exposes the hardware through both the block layer and the generic CD-ROM interface, handles low-level packet commands, and performs DMA-backed read requests against Dreamcast-specific MMIO registers.

## Important APIs/data structures
- `struct gdrom_unit gd`: global singleton holding disk state, request queue state, TOC cache, interrupt state, and registered block/CD metadata.
- `struct gdromtoc`: in-memory table-of-contents representation used by multisession queries.
- `struct gdrom_id`: fixed-layout identify data returned by `GDROM_COM_IDDEV`.
- `gdrom_ops`: `struct cdrom_device_ops` implementation for open, reset, events, and multisession handling.
- `gdrom_bdops`: `struct block_device_operations` wrapper that delegates ioctls and event handling to the CD-ROM core.
- `gdrom_mq_ops`: blk-mq entry point; `queue_rq` routes reads into the custom DMA path.
- Hardware-facing helpers such as `gdrom_identifydevice()`, `gdrom_spicommand()`, `gdrom_getsense()`, and `gdrom_readdisk_dma()`.

## Control flow
- Module init registers a platform driver and also registers a synthetic platform device named `gdrom`, so probe is self-triggered on supported builds.
- `probe_gdrom()` resets and diagnostics-tests the drive, prints identify data, allocates `cdrom_device_info`, blk-mq tag set, disk, IRQ handlers, DMA mode, TOC storage, then publishes the disk with `add_disk()`.
- Userspace open hits `gdrom_bdops_open()`, which serializes through `gdrom_mutex` and calls `cdrom_open()`, which in turn reaches `gdrom_open()` and sends a spin-up packet command.
- Read requests enter `gdrom_queue_rq()`. Only `REQ_OP_READ` is accepted; it programs Dreamcast DMA registers, sends a packet read command, waits for the DMA completion interrupt, and ends the request.
- Command completion and DMA completion are split between `gdrom_command_interrupt()` and `gdrom_dma_interrupt()`, which clear `gd.pending` or `gd.transfer` and wake wait queues.
- Removal tears down tag sets, IRQs, disk/CD registration, and heap allocations.

## Dependencies
- Linux block layer and blk-mq (`blk_mq_alloc_disk`, `blk_mq_end_request`).
- Linux CD-ROM core (`register_cdrom`, `cdrom_ioctl`, `cdrom_open`).
- Dreamcast/SuperH platform headers and MMIO definitions from `mach/dma.h` and `mach/sysasic.h`.
- Platform IRQ numbers `HW_EVENT_GDROM_CMD` and `HW_EVENT_GDROM_DMA`.

## Integration points
- Integrates with the generic block stack as a read-only disk named `gdrom`.
- Integrates with the CD-ROM subsystem for ioctl, media change, and multisession queries.
- Relies on Dreamcast platform-device registration rather than firmware discovery.
- Uses blk-mq with a single queue and contiguous DMA assumptions (`max_segments = 1`).

## Risks
- The driver is a singleton built around global state; multiple devices or re-entrancy patterns are not supported cleanly.
- Several waits busy-spin on MMIO bits with fixed timeouts, so wedged hardware can stall callers.
- DMA setup uses only the first bio page and assumes contiguous transfer memory; unsupported request shapes could fail or corrupt I/O if higher layers ever violate those assumptions.
- Error propagation is uneven: `gdrom_readdisk_dma()` always returns `BLK_STS_OK` after ending the request itself, so callers rely on the explicit completion status rather than the function return.
- TOC and sense handling use hardware-specific packet formats with limited validation.

## Test/build signals
- Built as part of the Dreamcast CD-ROM driver path; module metadata is present via `module_init`, `module_exit`, and `MODULE_*`.
- Probe success depends on `gdrom_execute_diagnostic()` returning ATA diagnostic value `1`.
- Runtime health signals include kernel logs from identify, TOC failures, and sense-key decoding.
- The file has no dedicated tests; practical validation is platform boot/probe plus successful block reads and CD-ROM ioctls.
