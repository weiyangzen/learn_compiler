# Research: sources/linux/sound/usb/usx2y/us144mkii_pcm.h

## Purpose
This header declares the shared PCM-facing API for the US-144MKII driver. It separates playback/capture operation exports, URB completion handlers, sample-rate configuration, routing helpers, trigger/hw-params helpers, and capture work handling from the large private driver header.

## Important APIs/Data Structures
It declares `tascam_pcm_hw`, `tascam_playback_ops`, `tascam_capture_ops`, `playback_urb_complete()`, `feedback_urb_complete()`, `capture_urb_complete()`, `tascam_stop_pcm_work_handler()`, `tascam_init_pcm()`, `us144mkii_configure_device_for_rate()`, routing helpers, `tascam_pcm_hw_params()`, `tascam_pcm_hw_free()`, `tascam_pcm_trigger()`, and `tascam_capture_work_handler()`.

## Control Flow
The header has no executable flow, but it defines the callback graph used at runtime: probe initializes PCM, ALSA calls PCM ops, trigger submits URBs, USB completions resubmit URBs and update ALSA periods, and work handlers stop streams or process capture blocks.

## Dependencies
It includes `us144mkii.h`, which already includes ALSA and USB headers. That inclusion relationship is circularly guarded and makes this header tightly coupled to `struct tascam_card`.

## Integration Points
`us144mkii.c` needs the completion handlers and PCM init declarations for URB allocation and probe. Playback, capture, and PCM implementation files use the shared declarations to cross-call routing and trigger logic.

## Risks
Because this header is pulled into `us144mkii.h`, new declarations can unintentionally widen dependencies for all implementation files. Mismatched declarations would break link-time integration across the split driver.

## Test/Build Signals
Successful module compilation is the primary signal. Useful static checks include ensuring every declared function is implemented exactly once and that callback signatures match ALSA and USB expectations.
