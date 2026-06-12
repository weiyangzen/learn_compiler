# Research: sources/linux/sound/usb/line6/capture.c

## Purpose
`capture.c` implements Line 6 isochronous audio capture URB setup, completion handling, ALSA capture buffer copying, and capture PCM operations.

## Important APIs/data structures
Public symbols are `snd_line6_capture_ops`, `line6_capture_copy()`, `line6_capture_check_period()`, `line6_create_audio_in_urbs()`, and `line6_submit_audio_in_all_urbs()`. It operates on `struct snd_line6_pcm` and its `line6_pcm_stream in` state.

## Control flow
Capture open applies rate constraints, acquires helper PCM resources, and installs capture hardware settings. URB creation allocates isochronous URBs for the configured input endpoint. Starting submits all free input URBs. Completion records the frame number, validates packet sizes, stores the last captured frame for monitoring/sync, copies data into the ALSA ring buffer if PCM capture is running, clears active/unlink bits, resubmits unless shutting down, and checks period completion.

## Dependencies
It depends on ALSA PCM APIs, USB isochronous URBs, `driver.h`, `pcm.h`, and playback-side helpers through shared PCM state.

## Integration points
`pcm.c` calls `line6_create_audio_in_urbs()` during PCM initialization and `line6_submit_audio_in_all_urbs()` when a capture stream starts. Playback/monitoring may use `prev_fbuf` and `prev_fsize`.

## Risks
The code assumes `LINE6_ISO_PACKETS == 1` and notes sync problems if `iso_buffers != 2` for some playback-side logic. Period callbacks temporarily drop the stream lock. Oversized packets indicate driver/device mismatch.

## Test/build signals
Runtime signals include URB submission failures, packet-too-large errors, capture period advancement, and clean stop after unlink bits. Build requires capture ops to match ALSA PCM callback signatures.
