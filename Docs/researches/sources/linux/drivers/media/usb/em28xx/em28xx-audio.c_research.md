# Research: sources/linux/drivers/media/usb/em28xx/em28xx-audio.c

## Purpose

`em28xx-audio.c` implements the ALSA extension for Empia em28xx devices that expose vendor-specific USB audio rather than a standard USB Audio Class interface. It binds through the em28xx extension mechanism, creates an ALSA capture-only sound card, manages isochronous audio URBs, and exposes AC97 mixer controls for boards whose audio processor is reachable through the em28xx core AC97 helpers.

The file is deliberately extension-oriented: it does not probe USB devices directly. Instead, `em28xx_alsa_register()` registers `audio_ops` with the core, and `em28xx_audio_init()` is called for already-created `struct em28xx` instances whose `usb_audio_type` is `EM28XX_USB_AUDIO_VENDOR`.

## Important APIs and Data Structures

- `struct em28xx_audio` fields under `dev->adev` hold ALSA and URB state: `sndcard`, `udev`, `urb`, `transfer_buffer`, `num_urb`, `period`, `users`, `stream_started`, `capture_pcm_substream`, `hwptr_done_capture`, `capture_transfer_done`, `slock`, and `wq_trigger`.
- `snd_em28xx_hw_capture` advertises fixed capture capabilities: 48 kHz, stereo, signed 16-bit little-endian, interleaved mmap-capable capture with period sizing later constrained from endpoint-derived `dev->adev.period`.
- `snd_em28xx_pcm_capture` provides the ALSA PCM callbacks: `open`, `close`, `prepare`, `trigger`, and `pointer`.
- `em28xx_cvol_new()` creates paired ALSA mixer controls for one AC97 register: a boolean switch and an integer volume control with `em28xx_db_scale`.
- `audio_ops` is the extension registration object with `.id = EM28XX_AUDIO`, `.init = em28xx_audio_init`, `.fini = em28xx_audio_fini`, `.suspend = em28xx_audio_suspend`, and `.resume = em28xx_audio_resume`.

Key local APIs:

- `em28xx_audio_urb_init()` discovers endpoint `EM28XX_EP_AUDIO`, derives isochronous packet sizing, allocates URBs and coherent buffers, and initializes iso frame descriptors.
- `em28xx_init_audio_isoc()` submits all prepared audio URBs.
- `em28xx_deinit_isoc_audio()` kills or unlinks submitted audio URBs.
- `em28xx_audio_isocirq()` is the URB completion path that copies samples into the ALSA runtime ring buffer and resubmits the URB.
- `snd_em28xx_capture_trigger()` flips `stream_started` and schedules deferred start/stop work.

## Control Flow

Module load calls `em28xx_alsa_register()`, which registers `audio_ops` with the core extension list. For each matching em28xx device, `em28xx_audio_init()` checks `dev->usb_audio_type`; non-vendor-audio devices are ignored. For vendor audio devices it increments the device reference, creates an ALSA card and capture PCM, installs mixer controls when AC97 is present, allocates audio URBs, and registers the card.

Opening the capture PCM takes `dev->lock`, rejects disconnected devices, selects a USB alternate setting when needed, unmutes and programs analog audio through `em28xx_audio_analog_set()`, increments `adev.users`, constrains ALSA period bytes around the endpoint-derived period, and records the active substream. Closing the PCM mutes the device, drops the user count, stops active streaming by scheduling `wq_trigger`, reapplies analog audio state, and releases the device reference.

Starting or stopping capture is split between ALSA trigger context and workqueue context. `snd_em28xx_capture_trigger()` only updates `adev.stream_started` and schedules `audio_trigger()`. The work item calls `em28xx_init_audio_isoc()` when streaming starts and `em28xx_deinit_isoc_audio()` when it stops. This keeps USB URB teardown/submission out of the immediate ALSA trigger path.

During streaming, `em28xx_audio_isocirq()` handles each completed isochronous URB. It skips fatal shutdown statuses, checks `stream_started`, copies each packet into `runtime->dma_area` with ring-buffer wrap handling, updates `hwptr_done_capture` and `capture_transfer_done`, calls `snd_pcm_period_elapsed()` when a period completes, then resubmits the URB with `GFP_ATOMIC`.

Suspend stops audio URBs and clears `stream_started`; resume schedules the trigger work, which only restarts transfer if the stream state says it should.

## Dependencies

This file depends on:

- em28xx core definitions from `em28xx.h`, especially `struct em28xx`, `struct em28xx_audio`, `EM28XX_EP_AUDIO`, `EM28XX_USB_AUDIO_VENDOR`, and extension registration declarations.
- Core em28xx helpers exported by `em28xx-core.c`: `em28xx_register_extension()`, `em28xx_unregister_extension()`, `em28xx_free_device()`, `em28xx_audio_analog_set()`, `em28xx_read_ac97()`, and `em28xx_write_ac97()`.
- Linux USB APIs for interface alternate setting, endpoint inspection, URB allocation, coherent DMA buffers, URB submission, and URB cancellation.
- ALSA core and PCM APIs for card creation, PCM device setup, runtime buffer management, mixer control registration, and period notification.
- AC97 register constants from `<sound/ac97_codec.h>`.

## Integration Points

The main integration point is the em28xx extension interface. `em28xx-cards.c` requests or initializes extensions after USB probe, and `em28xx-core.c` dispatches extension lifecycle callbacks. This audio extension therefore relies on `dev->usb_audio_type`, `dev->int_audio_type`, `dev->audio_mode.ac97`, `dev->board`, `dev->ifnum`, `dev->alt`, and endpoint descriptors already being established by the core and card setup paths.

The ALSA capture path integrates with the analog audio routing in `em28xx-core.c`. PCM open and close call `em28xx_audio_analog_set()` to select input, apply mute, program XCLK audio unmute, and configure AC97 input/output registers.

The USB path integrates with the device's vendor audio endpoint. `em28xx_audio_urb_init()` assumes audio endpoint address `EM28XX_EP_AUDIO` and hard-coded alternate setting selection: interface zero uses alternate setting 7, while nonzero audio-only interfaces use alternate setting 1.

## Risks

- The alternate-setting logic in `snd_em28xx_capture_open()` and `em28xx_audio_urb_init()` is fragile. Comments note that the intended endpoint selection is unclear and that the code may be touching `dev->alt` unnecessarily.
- Hardware format assumptions are fixed at 48 kHz, stereo, 16-bit little-endian. The period calculation also assumes 48 kHz audio and estimates packet layout from endpoint size and interval.
- The URB completion path copies data before taking the ALSA stream lock, then takes the lock only for pointer and period accounting. This mirrors the existing code but means buffer ownership expectations depend on ALSA runtime state remaining stable while the substream is active.
- Mixer operations lock `dev->lock` conditionally using nonblocking semantics derived from the active PCM substream flags. Deadlock or unexpected `-EAGAIN` behavior could surface if controls are manipulated concurrently with nonblocking capture operations.
- `em28xx_audio_resume()` schedules trigger work without restoring mixer state directly. The comment questions whether anything else is needed.
- If initialization fails after `kref_get(&dev->ref)` in `em28xx_audio_init()`, the local error paths free ALSA resources but do not visibly undo that reference in this file before returning the error.

## Test and Build Signals

Compile coverage should include the ALSA extension module and verify that the core exports used here are available. Useful build signals are unresolved-symbol failures around `em28xx_register_extension`, `em28xx_audio_analog_set`, AC97 helpers, or ALSA APIs.

Runtime signals come from kernel logs and ALSA device creation. Successful binding logs "Binding audio extension" and "Audio extension successfully initialized"; endpoint sizing logs report endpoint, interval, URB count, packet count, and URB size. ALSA capture tests should verify that opening the capture device programs analog audio, `arecord` receives 48 kHz stereo S16_LE data, period notifications advance, and closing capture mutes/stops URBs without resubmit errors.

Stress signals include disconnect while streaming, suspend/resume while capture is active, repeated open/close, mixer control get/put during capture, and devices with audio-only interfaces versus devices where audio shares the video interface.
