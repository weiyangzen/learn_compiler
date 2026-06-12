# Research: sources/linux/drivers/media/usb/em28xx/em28xx-core.c

## Purpose

`em28xx-core.c` provides common low-level services for the em28xx driver family. It wraps vendor USB control transfers, implements AC97 access and analog audio routing, controls GPIO/mode/capture registers, manages analog and digital USB transfer URBs, and owns the extension registration/dispatch lists used by V4L2, DVB, ALSA, and RC subdrivers.

The file is the shared runtime substrate behind the board/probe code in `em28xx-cards.c` and the feature extensions. Most exported functions operate on an already-initialized `struct em28xx`.

## Important APIs and Data Structures

Register and control-transfer APIs:

- `em28xx_read_reg_req_len()`, `em28xx_read_reg_req()`, and `em28xx_read_reg()` perform vendor USB IN control transfers through endpoint zero.
- `em28xx_write_regs_req()`, `em28xx_write_regs()`, and `em28xx_write_reg()` perform vendor USB OUT control transfers.
- `em28xx_write_reg_bits()` updates masked bits after reading the current register value.
- `em28xx_toggle_reg_bits()` flips masked bits.

AC97 and audio APIs:

- `em28xx_read_ac97()` and `em28xx_write_ac97()` access 16-bit AC97 registers through em28xx bridge registers.
- `struct em28xx_vol_itable inputs[]` maps `enum em28xx_amux` inputs to AC97 input registers.
- `struct em28xx_vol_otable outputs[]` maps `enum em28xx_aout` outputs to AC97 output registers.
- `em28xx_audio_analog_set()` selects/mutes analog audio, programs XCLK audio unmute, selects the bridge audio source, and configures AC97 input/output registers.
- `em28xx_audio_setup()` detects bridge audio configuration, identifies AC97 processors, classifies audio as none/I2S/AC97, and applies initial analog audio setup.

GPIO, mode, and capture APIs:

- `em28xx_find_led()` looks up a board LED by role.
- `em2828X_decoder_vmux()` programs built-in em2828x decoder routing for television, composite, or S-video input.
- `em28xx_capture_start()` enables or disables analog capture or transport-stream capture and updates capture LEDs.
- `em28xx_gpio_set()` applies a board `struct em28xx_reg_seq`.
- `em28xx_set_mode()` switches between suspend, analog, and digital modes and applies the associated GPIO sequence.

USB transfer APIs:

- `em28xx_uninit_usb_xfer()` kills, frees, and clears transfer URBs/buffers for analog or digital mode, then stops capture.
- `em28xx_stop_urbs()` stops digital URBs without freeing the arrays.
- `em28xx_alloc_urbs()` allocates analog or digital bulk/isochronous URBs and data buffers.
- `em28xx_init_usb_xfer()` installs the data-copy callback, optionally allocates URBs, clears bulk halts, starts capture, and submits URBs.
- `em28xx_irq_callback()` is the common completion handler that invokes `dev->usb_ctl.urb_data_copy()` under `dev->slock` and resubmits the URB.

Extension APIs:

- `em28xx_register_extension()` and `em28xx_unregister_extension()` add/remove `struct em28xx_ops` providers and run init/fini against existing devices.
- `em28xx_init_extension()` and `em28xx_close_extension()` add/remove devices from the core device list and run extension init/fini callbacks.
- `em28xx_suspend_extension()` and `em28xx_resume_extension()` dispatch power-management callbacks to all registered extensions.

## Control Flow

Low-level register access checks `dev->disconnected`, validates transfer length, serializes endpoint-zero control transfers with `dev->ctrl_urb_lock`, uses `dev->urb_buf` as the temporary transfer buffer, translates USB errors, and optionally delays after writes using `dev->wait_after_write`.

AC97 access waits for the bridge AC97 bus to become idle using `em28xx_is_ac97_ready()`. Reads write the target register with the read bit set, then read the low/high data registers. Writes place the little-endian 16-bit value into the data registers and then write the AC97 address. Higher-level audio setup reads the bridge chip config, classifies audio mode, probes AC97 vendor/features when present, reports the detected processor, then calls `em28xx_audio_analog_set()`.

Analog audio routing first handles boards with no internal audio by applying only the selected input GPIO. For AC97 boards it mutes all outputs, updates XCLK with or without `EM28XX_XCLK_AUDIO_UNMUTE`, selects bridge audio source and GPIO, configures AC97 inputs, powers/configures the AC97 ADC path, writes volume/mute to selected outputs, and optionally sets AC97 record source.

Mode and capture control are layered. `em28xx_set_mode()` changes `dev->mode` and applies suspend, DVB, or input GPIO sequences. `em28xx_capture_start()` then programs capture enable registers according to chip generation, mode, primary/secondary TS, and transfer type. Newer chips use `EM2874_R5D_TS1_PKT_SIZE`, `EM2874_R5E_TS2_PKT_SIZE`, and `EM2874_R5F_TS_ENABLE`; older analog paths use USB suspend and VIN enable registers.

USB transfer startup begins with `em28xx_init_usb_xfer()`. For analog mode it allocates fresh URBs through `em28xx_alloc_urbs()`; for digital mode it assumes buffers may already be allocated and skips allocation. Bulk endpoints are cleared with `usb_clear_halt()`. Wait queues are initialized, capture is enabled, and every URB is submitted. Completion callbacks copy data through the caller-provided `urb_data_copy` function and resubmit the URB until stopped or killed.

Extension registration uses two global lists protected by `em28xx_devlist_mutex`: one for active devices and one for registered extension providers. Registering an extension initializes it for all existing devices, including `dev_next` secondary TS devices. Initializing a device adds it to the list and invokes every registered extension. Closing/unregistering runs fini callbacks in the corresponding direction and removes list entries.

## Dependencies

This file depends on:

- `em28xx.h` for the central device structures, board definitions, mode enums, register constants, endpoint state, USB buffer structures, extension operation structures, audio enums, and helper macros.
- Linux USB APIs for control messages, pipes, URBs, halt clearing, and USB error translation.
- Kernel synchronization primitives: mutexes, spinlocks, wait queues, lists, jiffies timeouts, and sleep helpers.
- AC97 constants and helpers from `<sound/ac97_codec.h>`, including register numbers and `ac97_return_record_select()`.
- Vmalloc and slab allocation APIs for buffer/device memory used indirectly by transfer setup.
- Board metadata initialized by `em28xx-cards.c`, especially `dev->board`, `INPUT()`, GPIO sequences, LED tables, audio fields, endpoint fields, and chip IDs.

## Integration Points

The core register functions are assigned into `dev->em28xx_*` function pointers by `em28xx_init_dev()` in `em28xx-cards.c`, and are exported for other em28xx modules. Audio extension code uses `em28xx_audio_analog_set()`, `em28xx_read_ac97()`, and `em28xx_write_ac97()` for ALSA mixer and capture setup.

V4L2 and DVB transfer implementations integrate through `em28xx_init_usb_xfer()` by providing an `urb_data_copy` callback that understands analog video/VBI or transport-stream data. The shared completion handler is intentionally data-agnostic and delegates packet parsing to that callback.

Board GPIO sequences defined in `em28xx-cards.c` are interpreted by `em28xx_gpio_set()`. Capture LEDs described in board metadata are controlled by `em28xx_capture_start()`.

The extension system is the glue between core USB probe/lifecycle code and feature modules. `em28xx-cards.c` calls `em28xx_init_extension()`, `em28xx_close_extension()`, `em28xx_suspend_extension()`, and `em28xx_resume_extension()`, while modules such as `em28xx-audio.c` call `em28xx_register_extension()` and `em28xx_unregister_extension()`.

## Risks

- Register read-modify-write helpers are not atomic with respect to other code touching the same register unless higher-level callers serialize operations externally.
- AC97 setup has best-effort behavior in several places: failed individual AC97 writes often warn but continue, and unknown processors may still proceed as `EM28XX_AC97_OTHER`.
- `em28xx_audio_setup()` can disable vendor audio if AC97 detection fails, which affects whether ALSA extension binding happens later.
- `em28xx_capture_start()` contains several duplicated chip-specific TS programming blocks and magic register values. Changes to chip IDs, TS mode, or endpoint sizing can easily regress one path while leaving another intact.
- `em28xx_alloc_urbs()` uses `URB_FREE_BUFFER` while also storing buffers in `usb_bufs->buf`; teardown frees URBs and then frees `usb_bufs->buf` pointer arrays, but not individual buffers, relying on URB ownership semantics.
- `em28xx_init_usb_xfer()` does not allocate digital buffers and assumes another path has already prepared them. Calling it for digital mode without prior allocation would dereference missing URBs.
- The extension list callbacks run under `em28xx_devlist_mutex`. Extension init/fini/suspend/resume code must avoid lock inversions or blocking patterns that expect the same mutex.
- The common URB completion handler resubmits after invoking a driver-provided data-copy callback. Callback errors are not represented in this interface.

## Test and Build Signals

Build signals should verify exported symbols for register I/O, AC97 access, audio setup, GPIO/mode control, URB setup/teardown, and extension registration. Configurations with ALSA, DVB, V4L2, and media-controller-related modules exercise the broadest set of dependents.

Runtime smoke tests include successful USB control register reads/writes during probe, correct AC97 detection logs, analog audio routing changes when inputs/mute change, mode transitions between suspend/analog/digital, and capture LED changes. Transfer tests should cover analog isochronous, analog bulk, DVB isochronous, DVB bulk, stop/restart, disconnect while URBs are active, and endpoint stall recovery for bulk transfers.

Power-management tests should confirm extension suspend/resume dispatch and that active transfers stop and resume consistently through each feature module. Concurrency tests should stress simultaneous control operations, URB completion, disconnect, and extension unregister paths.
