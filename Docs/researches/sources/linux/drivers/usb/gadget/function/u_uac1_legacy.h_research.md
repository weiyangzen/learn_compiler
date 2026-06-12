# Research: sources/linux/drivers/usb/gadget/function/u_uac1_legacy.h

## Purpose
This header defines the legacy USB Audio Class 1 helper interface that bridges gadget audio streams to existing ALSA device files.

## Important APIs and Data Structures
Default path macros identify playback PCM, capture PCM, and control device files. `UAC1_OUT_EP_MAX_PACKET_SIZE`, `UAC1_REQ_COUNT`, and `UAC1_AUDIO_BUF_SIZE` define legacy buffering defaults. `struct gaudio_snd_dev` stores a parent card, opened file, ALSA substream, and negotiated access/format/channels/rate. `struct gaudio` embeds the USB function, gadget pointer, and control/playback/capture sound-device slots. `struct f_uac1_legacy_opts` stores request sizing, device filenames, allocation ownership flags, bound flag, mutex, and refcount.

## Control Flow
Legacy UAC1 setup fills `f_uac1_legacy_opts`, initializes `struct gaudio`, calls `gaudio_setup()` to open the ALSA device files, then uses `u_audio_playback()` to forward received audio data. Cleanup closes the opened files through `gaudio_cleanup()`.

## Dependencies
The header depends on Linux device/error, USB audio/composite, ALSA core/PCM/params, and the legacy implementation in `u_uac1_legacy.c`.

## Integration Points
Legacy UAC1 function code uses this API rather than the newer `u_audio.h` virtual ALSA card. Configfs or legacy parameters can override the ALSA file paths and request sizes.

## Risks
Filename pointers have separate allocation flags, so ownership must be respected. The design depends on external ALSA device files and fixed default hardware parameters. The `gaudio` struct still has a TODO marker, indicating limited abstraction compared with newer UAC helpers.

## Test and Build Signals
Build signal is legacy UAC1 compilation. Runtime checks include configured device-file opens, correct playback channel/rate reporting, successful USB-to-ALSA playback, optional capture file handling, and cleanup without leaked file references.
