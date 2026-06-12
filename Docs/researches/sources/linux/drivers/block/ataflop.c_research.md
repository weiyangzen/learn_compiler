# Research: sources/linux/drivers/block/ataflop.c

## Purpose
`ataflop.c` implements the Atari floppy block driver. It exposes floppy disks through the Linux block layer, translates block requests into WD1772 controller commands, manages Atari ST-DMA transfers, and handles media probing, format selection, disk-change detection, and track buffering.

## Important APIs/data structures
- `struct atari_disk_type` describes supported media geometries: sectors per track, block count, controller speed, and track stretching.
- `struct atari_floppy_struct unit[FD_MAX_UNITS]` stores per-drive state such as current media type, current track, write-protect status, open reference state, block disks, and blk-mq tag set.
- `ataflop_queue_rq()` is the block-layer submission entry point. It captures the request, acquires ST-DMA ownership, derives geometry, and kicks the controller state machine.
- `floppy_open()`, `floppy_release()`, `fd_ioctl()`, and `floppy_check_events()` provide the block-device control surface.
- Low-level controller helpers include `fd_select_drive()`, `fd_select_side()`, `fd_calibrate()`, `fd_seek()`, `fd_rwsec()`, `fd_writetrack()`, `finish_fdc()`, and the interrupt/timer callbacks paired with them.

## Control flow
- Module init in `atari_floppy_init()` allocates blk-mq tag sets and `gendisk` objects, allocates STRAM DMA buffers, registers the default `fd0`/`fd1` disks, probes attached drives via `config_types()`, and finally registers the floppy block major for on-demand minor instantiation.
- Normal I/O starts in `ataflop_queue_rq()`. The function serializes access with `fd_request` and the ST-DMA lock, selects the active disk format, initializes request globals (`ReqCmd`, `ReqBlock`, `ReqBuffer`, etc.), then calls `do_fd_action()`.
- `do_fd_action()` drives a staged state machine: select drive, calibrate if track is unknown, seek if head position is wrong, then execute either sector I/O or formatting.
- Completion is interrupt-driven through `floppy_irq()`, which dispatches the current `FloppyIRQHandler`. Read/write completion flows through `fd_rwsec_done()`/`fd_rwsec_done1()`, which validate controller status, handle probing retries, copy DMA data, advance multi-sector requests, and either continue or end the request.
- Cleanup after a request goes through `finish_fdc()` and `finish_fdc_done()`, which optionally issue a dummy seek to refresh write-protect visibility, restart change-detection timers, arm motor-off handling, and release ST-DMA ownership.
- User control paths include geometry ioctls (`FDGETPRM`, `FDSETPRM`, `FDDEFPRM`, `FDCLRPRM`), track formatting via `FDFMTTRK`, and open-time media revalidation.

## Dependencies
- Linux block layer and blk-mq APIs: `blk_mq_alloc_disk`, `blk_update_request`, `add_disk`, `set_capacity`, `block_device_operations`.
- Atari platform support: `asm/atari_stdma.h`, `asm/atari_stram.h`, `asm/atariints.h`, PSG and DMA hardware registers, `ATARIHW_PRESENT()` feature checks.
- Kernel timers, completions, and locking primitives: `DEFINE_TIMER`, `completion`, `mutex`, spinlock, local IRQ masking.

## Integration points
- Exposes block devices on `FLOPPY_MAJOR` with one base disk plus dynamically allocated format-specific minors.
- Integrates with the generic disk event path through `.check_events = floppy_check_events`, using write-protect transitions and synthetic changes to force media revalidation.
- Cooperates with blk-mq while still relying on a single in-flight request and driver-global state because the hardware is strictly serialized.
- Uses STRAM and Atari DMA/cache maintenance helpers to satisfy hardware DMA addressing requirements.

## Risks
- The driver depends heavily on global mutable request state (`fd_request`, `Req*`, `SelectedDrive`, `NeedSeek`), so concurrency bugs would be severe if the single-request assumptions are violated.
- Media-change detection is intentionally conservative and can report false positives, especially for write-protected media.
- Error recovery is stateful and retry-based; prolonged controller faults can force recalibration loops or request failure after `MAX_ERRORS`.
- Hardware-specific timing, timer races, and dummy-seek logic are critical to correctness; regressions here could break interrupt delivery or ST-DMA ownership handoff.

## Test/build signals
- Build gating is platform-specific at runtime: `atari_floppy_init()` returns `-ENODEV` unless `MACH_IS_ATARI`.
- The source uses `module_init()`/`module_exit()`, `MODULE_DESCRIPTION`, and `MODULE_LICENSE`, indicating standalone module support.
- Internal validation signals include extensive `printk()` error paths, retry thresholds, media-probing messages, and dynamic disk capacity updates during autodetection.
- Functional smoke signals would center on request submission, format ioctls, media-change reopening, and timeout/error handling paths rather than on a dedicated self-test.
