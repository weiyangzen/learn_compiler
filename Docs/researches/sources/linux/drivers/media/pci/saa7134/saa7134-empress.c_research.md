# Research: sources/linux/drivers/media/pci/saa7134/saa7134-empress.c

## Purpose

`saa7134-empress.c` provides MPEG capture support for saa7134 boards with an Empress/SAA6752HS encoder. It registers a separate V4L2 MPEG video node, uses the shared TS DMA queue, forwards format and control operations to V4L2 subdevices, and starts or stops the MPEG encoder stream.

## Important APIs/Data Structures

- Module parameter `empress_nr[]` controls the registered MPEG video device numbers.
- `saa7134_empress_qops` wraps shared TS vb2 operations with Empress-specific start/stop sequencing.
- `ts_fops` and `ts_ioctl_ops` expose read, poll, mmap, standard vb2 ioctls, tuner/input/std controls, and MPEG format operations.
- `saa7134_empress_template` provides the V4L2 video-device template.
- `empress_ops` is a `struct saa7134_mpeg_ops` with init/fini/signal-change hooks.
- Per-device fields used include `empress_dev`, `empress_sd`, `empress_ctrl_handler`, `empress_vbq`, `empress_workqueue`, `empress_started`, `ts_q`, `ts`, and shared video/audio controls.

## Control Flow

Module load registers `empress_ops` with the core MPEG registry. `empress_init()` allocates and configures a video device, builds a filtered control handler from core controls and encoder subdevice controls, initializes a vb2 queue backed by `dev->ts_q`, registers the node, and schedules an initial signal update.

Streaming begins in `start_streaming()`, which first delegates queue conflict/setup checks to `saa7134_ts_start_streaming()`. It then selects any board-specific encoder initialization detail, calls all subdevices' core `init`, unmutes I2S/audio output, and marks the Empress path active. `stop_streaming()` stops TS streaming, resets `SAA7134_SPECIAL_MODE`, mutes audio, and clears the started flag. Format ioctls translate between V4L2 pixel format and subdevice media-bus format while always presenting `V4L2_PIX_FMT_MPEG`.

`empress_fini()` flushes pending work, unregisters the video device, frees controls, and clears the pointer. Module unload unregisters the ops from the core.

## Dependencies

The file depends on the saa7134 core and register header, TS helpers from `saa7134-ts.c`, V4L2 file/ioctl/control/event APIs, vb2 DMA SG memory, and an encoder subdevice created by core probe through I2C. It relies on core video/tuner/std helper ioctls for shared analog controls.

## Integration Points

- Attached by `saa7134_ts_register()` when a board advertises `SAA7134_MPEG_EMPRESS`.
- Shares `dev->ts_q` and TS DMA channel with DVB and other MPEG paths; `saa7134_ts_start_streaming()` enforces planar-video conflict handling.
- Uses `saa_call_all()` to communicate format and initialization to subdevices, especially the SAA6752HS encoder.
- Merges a filtered subset of core controls with encoder controls into the Empress video node.
- Signal-change notifications from the core MPEG ops schedule `empress_workqueue`.

## Risks

- The Empress queue explicitly excludes `VB2_USERPTR` because the DMA engine requires page-aligned starts; adding userptr without stricter validation would be unsafe.
- Audio mute and `SAA7134_SPECIAL_MODE` reset sequencing is timing-sensitive and uses fixed sleeps.
- The control handler depends on `dev->empress_sd` being available before init; missing encoder subdevice support reduces the node's functional surface.
- `empress_signal_update()` currently only logs signal state, so consumers should not expect user-visible signal events from this path.
- The source snapshot contains a duplicated `if (dev->empress_sd)` line in `empress_init()`, a local build-quality warning.

## Test/Build Signals

- Build should include the saa7134 core, TS helpers, and SAA6752HS subdevice support.
- Probe logs should show a registered `[mpeg]` V4L2 device for Empress-capable boards.
- Runtime tests should verify `VIDIOC_G/S/TRY_FMT`, MPEG streaming through read and mmap, streamoff cleanup, audio mute/unmute, and analog tuner/std ioctls on the MPEG node.
- Reload tests should validate `saa7134_ts_register()` ordering both when the Empress module loads before and after the core device probes.
