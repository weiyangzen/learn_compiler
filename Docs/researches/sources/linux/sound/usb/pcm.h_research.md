# Research: sources/linux/sound/usb/pcm.h

## Purpose
This header exposes the USB audio PCM helper interface used by stream setup, power management, offload support, and other USB audio submodules. It declares format lookup, endpoint parameterization, buffer allocation, and suspend/resume helpers implemented in `pcm.c`.

## Important APIs/Data Structures
The declarations operate on `struct snd_pcm`, `struct snd_usb_stream`, `struct snd_usb_substream`, `struct snd_usb_audio`, `struct audioformat`, `struct snd_pcm_hw_params`, and `struct list_head`. Key APIs are `snd_usb_set_pcm_ops()`, `snd_usb_pcm_suspend()`, `snd_usb_pcm_resume()`, `snd_usb_pcm_has_fixed_rate()`, `snd_usb_init_pitch()`, `snd_usb_preallocate_buffer()`, `snd_usb_audioformat_set_sync_ep()`, `snd_usb_find_format()`, `snd_usb_find_substream_format()`, `snd_usb_hw_params()`, and `snd_usb_hw_free()`.

## Control Flow
This header has no runtime control flow. It defines the call graph boundary: stream construction attaches PCM ops and preallocates buffers, format parsing can set sync endpoints and query matching formats, normal PCM callbacks and offload paths can apply/free hardware parameters, and suspend/resume code can delegate UAC3 power-domain changes.

## Dependencies
Including files must already know the USB audio and ALSA PCM types referenced in the prototypes. Implementations and callers depend on local definitions from the USB audio core, especially `struct audioformat` and `struct snd_usb_substream`.

## Integration Points
`pcm.h` is used by the USB audio core and by the Qualcomm offload module in `sources/linux/sound/usb/qcom/qc_audio_offload.c`, which calls `snd_usb_hw_params()` and `snd_usb_hw_free()` for DSP-owned streams. It also provides exported helpers used by format parsing and stream registration paths.

## Risks
The header exposes low-level lifecycle helpers, so callers must respect the same locking, runtime PM, and endpoint ownership assumptions as normal ALSA PCM callbacks. Calling `snd_usb_hw_params()` or `snd_usb_hw_free()` outside the expected open/close state can race with normal PCM users unless `subs->opened` and relevant locks are maintained.

## Test/Build Signals
Build validation is any compile unit including this header with complete forward declarations and matching function signatures. Runtime validation comes from both normal ALSA PCM operation and offload paths successfully using the exported helpers without endpoint leaks or mismatched power state.
