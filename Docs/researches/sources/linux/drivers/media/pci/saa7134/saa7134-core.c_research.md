# Research: sources/linux/drivers/media/pci/saa7134/saa7134-core.c

## Purpose

`saa7134-core.c` is the central PCI/V4L2 driver core for Philips/NXP SAA7130, SAA7133, SAA7134, and SAA7135 capture cards. It owns module parameters, PCI probe/remove, MMIO mapping, IRQ handling, common DMA page-table and buffer queue helpers, media/V4L2 device registration, suspend/resume, and the MPEG subdriver registration bus used by DVB, Empress, and GO7007 support.

## Important APIs/Data Structures

- Module parameters configure debug output, ALSA DMA sound loading, PCI latency, userptr support, per-card video/VBI/radio node numbers, tuner override, and board override.
- Global driver state includes `saa7134_devlist_lock`, `saa7134_devlist`, `mops_list`, `saa7134_devcount`, and exported DMA sound hooks `saa7134_dmasound_init`/`saa7134_dmasound_exit`.
- GPIO helpers `saa7134_track_gpio()` and `saa7134_set_gpio()` abstract direct register manipulation and are exported for subdrivers.
- DMA helpers include `saa7134_buffer_count()`, `saa7134_buffer_startpage()`, `saa7134_buffer_base()`, `saa7134_pgtable_alloc()`, `saa7134_pgtable_build()`, `saa7134_pgtable_free()`, `saa7134_buffer_queue()`, `saa7134_buffer_finish()`, `saa7134_buffer_next()`, `saa7134_buffer_timeout()`, `saa7134_stop_streaming()`, and `saa7134_set_dmabits()`.
- MPEG subdriver API is `saa7134_ts_register()`/`saa7134_ts_unregister()` using `struct saa7134_mpeg_ops`.
- PCI entry points are `saa7134_initdev()` and `saa7134_finidev()` through `struct pci_driver saa7134_pci_driver`.

## Control Flow

On module load, `saa7134_init()` registers the PCI driver. `saa7134_initdev()` allocates `struct saa7134_dev`, registers a V4L2 device, enables PCI, selects the board from PCI ID or module parameters, maps BAR0, runs early board/hardware init, requests the shared IRQ, registers I2C, runs late board/hardware init, creates helper subdevices, attaches any already-loaded MPEG ops, registers video/VBI/radio nodes, initializes optional DMA sound, asynchronously requests submodules, and registers the media device when media-controller support is enabled.

The IRQ handler loops up to ten times reading and acknowledging `SAA7134_IRQ_REPORT`, dispatching video, VBI, TS/MPEG, and GPIO remote events. It preserves DMA sound interrupts for the ALSA submodule and disables noisy interrupt sources if the handler appears to loop. DMA queue flow is shared by video, VBI, and TS: buffers are queued under `dev->slock`, activated through a per-buffer callback, completed by IRQ paths, advanced to the next queued buffer, or failed by timeout/reset.

Removal flushes pending module requests, tears down DMA sound, disables IRQs and hardware, finalizes subsystems, detaches MPEG ops, unregisters I2C and V4L2 devices, frees IRQ/MMIO resources, unregisters media state, and frees `dev`. Suspend disables IRQs/DMA and timers, while resume reinitializes hardware, remutes/restores audio, reopens active IR, requeues current buffers, and reenables DMA bits.

## Dependencies

This file depends on `saa7134.h` and `saa7134-reg.h` for device structures, board tables, register names, and register access macros. It calls into companion subsystems such as video, VBI, TS, input, TV audio, board setup, I2C, tuner/subdev handling, vb2, V4L2, media controller, PCI, DMA mapping, IRQ, workqueue, timer, and PM APIs. It exposes symbols used by ALSA, DVB, Empress, GO7007, TS, and other saa7134 modules.

## Integration Points

- `request_module_async()` dynamically loads `saa7134-empress`, `saa7134-dvb`, `saa7134-go7007`, and optionally `saa7134-alsa` according to board capabilities.
- `mops_list` lets MPEG subdrivers register independently of PCI probe order; already-probed devices are attached when an ops provider loads, and loaded ops are attached during device probe.
- V4L2 nodes are built from video/radio templates and per-device queue/control handlers.
- IRQ dispatch calls subsystem completion hooks and optional `dev->mops->irq_ts_done`.
- Media-controller graph creation ties video decoder pads to V4L2 devices when enabled.

## Risks

- DMA queue state is shared across IRQ, timer, streamoff, suspend, and resume paths; missing lock coverage or stale `q->curr` state can corrupt queue ownership or double-complete buffers.
- `saa7134_stop_streaming()` invokes the timeout callback after dropping queued buffers, so callers rely on the timeout path to handle active buffer cleanup and timer deletion correctly.
- IRQ storm mitigation disables sources based on the last report bit, which can mask real hardware events if status interpretation is wrong.
- Probe error paths span many partially initialized subsystems; list membership, IRQ, I2C, and media-device lifetime must stay in strict order.
- The source as present contains duplicated local declarations in `saa7134_pgtable_alloc()`, which is a build risk in this snapshot.

## Test/Build Signals

- Kernel build coverage should include the base saa7134 module and all enabled companion modules because this file exports core symbols and calls subsystem init/fini functions.
- Runtime probe logs should show PCI discovery, board selection, V4L2 node registration, optional submodule requests, and no IRQ looping warnings.
- Streaming tests should exercise video, VBI, TS/MPEG, streamoff, timeout recovery, suspend/resume, and module unload.
- `modprobe saa7134` with board/tuner overrides, `i2c_scan`, and debug parameters can validate probe fallback and bus setup paths without touching checklist state.
