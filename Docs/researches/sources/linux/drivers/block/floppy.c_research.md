# Research: sources/linux/drivers/block/floppy.c

## Purpose
`floppy.c` is the legacy Linux block driver for floppy disk controllers and drives. It owns the full lifecycle of floppy access: controller discovery, IRQ/DMA setup, drive/media probing, request scheduling, raw command execution, geometry handling, and userspace control through block-device operations and ioctls. The file combines hardware-facing controller logic with block-layer integration, which makes it both the transport driver and the policy layer for floppy media detection and formatting.

## Important APIs/Data Structures
- `struct floppy_drive_params`, `struct floppy_drive_struct`, `struct floppy_fdc_state`, and `struct floppy_write_errors` are the core per-drive and per-controller state containers. They track geometry assumptions, media-change flags, controller version/state, error counters, and open/reference state.
- `floppy_type[]` is the built-in geometry table used for known floppy formats and autodetection fallback.
- `floppy_reqs`, `current_req`, and `floppy_lock` implement the request backlog that bridges blk-mq submission to the driver’s single-controller execution model.
- `tag_sets[]`, `disks[][]`, `opened_disk[]`, and `floppy_fops` connect the driver to the block layer. `floppy_alloc_disk()` builds `gendisk` instances and `floppy_mq_ops.queue_rq = floppy_queue_rq` is the blk-mq entry point.
- `raw_cmd`, `default_raw_cmd`, `reply_buffer[]`, `cont`, and the `struct cont_t` continuations coordinate multistage FDC command execution across interrupts, timers, and bottom-half work.
- `floppy_interrupt()`, `output_byte()`, `result()`, `setup_DMA()`, `seek_floppy()`, `rw_interrupt()`, `reset_fdc()`, and `user_reset_fdc()` are the hardware-facing primitives for programming and recovering the controller.
- `floppy_open()`, `floppy_release()`, `fd_ioctl()`, `fd_compat_ioctl()`, `floppy_check_events()`, `floppy_revalidate()`, and `fd_getgeo()` are the public block-device entry points exposed through `struct block_device_operations`.

## Control Flow
- Initialization starts in `floppy_init()`, which defers to `do_floppy_init()` asynchronously for built-in kernels and directly for modules. `do_floppy_init()` allocates the ordered workqueue, per-drive blk-mq tag sets, default disks, block major registration, platform driver registration, drive type configuration, IRQ/DMA resources, and controller reset/version probing.
- Request submission enters through `floppy_queue_rq()`. The function starts the blk-mq request, checks basic driver state, serializes access with `fdc_busy`, appends the request to `floppy_reqs`, arms watchdog timeout state, and schedules `process_fd_request()`.
- `process_fd_request()` installs the read/write continuation (`rw_cont`) and schedules `redo_fd_request()`. `redo_fd_request()` selects the next request with `set_next_request()`, maps it to a drive/controller, starts the motor, checks media change state, performs format autodetection when geometry is unknown, builds the raw FDC command via `make_raw_rw_request()`, and schedules `floppy_start()` for hardware execution.
- Completion is interrupt-driven. `floppy_interrupt()` dispatches to the current continuation handler, such as `seek_interrupt()`, `rw_interrupt()`, `recal_interrupt()`, or `reset_interrupt()`. Those handlers interpret controller result bytes, retry/recalibrate/reset on failure, and end requests through `request_done()` and `floppy_end_request()`.
- Open/revalidate flow is tightly coupled to media detection. `floppy_open()` prevents aliasing across multiple device nodes for the same physical drive, allocates the DMA track buffer lazily, validates disk-change state, and may call `floppy_revalidate()`. Revalidation either polls the drive or submits a read of block 0 through `__floppy_read_block_0()` to trigger autodetection and writable/media-present checks.
- Teardown for modules runs through `floppy_module_exit()`, which unregisters block/platform devices, destroys work and timers, drops disks/tag sets, cancels delayed work, releases IRQ/DMA if still held, and ejects media.

## Dependencies
- Block layer integration: `blk-mq`, `gendisk`, `request`, `bio`, `block_device_operations`, `disk_check_media_change()`, `device_add_disk()`, and `__register_blkdev()`.
- Platform/core kernel facilities: workqueues, delayed work, timers, wait queues, completions, mutexes, spinlocks, async init, PM resume hooks, and module/init macros.
- Architecture-specific floppy and DMA support: `asm/floppy.h`, `asm/dma.h`, `asm/irq.h`, plus helper macros such as `fd_request_irq()`, `fd_request_dma()`, `fd_free_dma()`, and `fd_disable_dma()`.
- Hardware/resource APIs: I/O port accessors, `request_region()/release_region()`, FDC register constants from `linux/fdreg.h`, and CMOS drive type data via `linux/mc146818rtc.h`.
- Userspace ABI surfaces: `linux/fd.h`, `linux/hdreg.h`, compat ioctl structs, and the floppy-specific raw-command ioctls.

## Integration Points
- The file registers block devices on `FLOPPY_MAJOR`, exposes removable `fd*` disks, and lazily probes additional format-specific minors through `floppy_probe()`.
- It integrates with the kernel platform bus through `floppy_driver` and per-drive `platform_device` objects, mainly to attach device attributes like `cmos` and support PM resume.
- It depends on architecture glue from `asm/floppy.h` for controller addresses, IRQ/DMA request helpers, and platform quirks. That means the driver’s behavior is partly defined outside this file.
- Media-change and partitionless removable-disk semantics are surfaced to the generic block layer through `disk->events = DISK_EVENT_MEDIA_CHANGE` and `GENHD_FL_NO_PART`.
- Module parameters (`floppy`, `FLOPPY_IRQ`, `FLOPPY_DMA`) and boot parameters parsed by `floppy_setup()` provide runtime configuration for controller topology and hardware quirks.

## Risks
- The file is highly stateful and interrupt-sensitive. Global mutable state such as `current_req`, `current_drive`, `raw_cmd`, `cont`, `fdc_busy`, and shared buffers increases the risk of subtle races or recovery bugs.
- Error handling is spread across retries, timers, recalibration, reset paths, and format autodetection. Regressions in one continuation path can surface as hangs, unexpected media-change failures, or silent request loss.
- DMA setup is fragile. The code has hard-DMA and virtual-DMA fallback behavior, lazy buffer allocation, and architecture-dependent helpers; mistakes here can cause corruption or non-obvious failures on low-memory or unusual platforms.
- The driver mixes policy and mechanism in one file: controller probing, media management, raw commands, compatibility ioctls, and blk-mq request flow are all interwoven. Refactoring is risky because local changes often affect unrelated legacy behavior.
- The initialization and exit paths handle partially initialized resources across many loops and labels. Cleanup mistakes can leak regions, IRQ/DMA reservations, timers, or disks.

## Test/Build Signals
- The file is directly buildable as a module or built-in driver via `module_init()`/`module_exit()` and `MODULE_ALIAS_BLOCKDEV_MAJOR(FLOPPY_MAJOR)`, so the normal signal is successful kernel compile/link with the target architecture’s floppy glue available.
- Runtime signals are mostly behavioral: successful controller version detection in `do_floppy_init()`, successful IRQ/DMA/resource acquisition in `floppy_grab_irq_and_dma()`, and correct creation of `fd*` disks and per-drive platform devices.
- The presence of `CONFIG_COMPAT` ioctl handlers and extensive module/boot parameter parsing suggests compatibility testing across 32-bit userspace, removable-media events, raw-command tooling, and non-default hardware settings is important.
- There are no selftests in this file. Practical validation would depend on kernel boot logs, open/read/write/format/eject flows, media-change detection, and suspend/resume coverage on real or emulated floppy hardware.
