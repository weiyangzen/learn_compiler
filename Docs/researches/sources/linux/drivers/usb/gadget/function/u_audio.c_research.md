# Research: sources/linux/drivers/usb/gadget/function/u_audio.c

## Purpose
This file implements the shared USB Audio Class gadget ALSA-card utility used by UAC function drivers. It creates a virtual ALSA PCM device, exposes mixer/rate/pitch controls, manages isochronous USB requests for playback and capture, and provides exported helpers for stream start/stop, sample-rate changes, mute, volume, and suspend state.

## Important APIs and Data Structures
The exported surface is `g_audio_setup()`, `g_audio_cleanup()`, `u_audio_start_capture()`, `u_audio_stop_capture()`, `u_audio_start_playback()`, `u_audio_stop_playback()`, sample-rate getters/setters, mute/volume getters/setters, and `u_audio_suspend()`. `struct snd_uac_chip` owns the ALSA card/PCM plus playback timing residue. `struct uac_rtd_params` stores per-stream runtime state: current substream, ring-buffer pointer, endpoint requests, feedback request, sample rate, pitch, feature-unit IDs, ALSA control IDs, mute/volume state, and a spinlock.

## Control Flow
`g_audio_setup()` allocates runtime state for enabled playback/capture channel masks, creates an ALSA card and PCM substreams, registers optional pitch, mute, volume, and volatile rate controls, assigns managed PCM buffers, and registers the card. Stream start helpers configure endpoints by gadget speed, enable endpoints, allocate or reuse request arrays, assign request buffers from per-stream ring buffers, queue isochronous requests, and mark the rate control active. Completion handlers copy between USB request buffers and ALSA DMA ring buffers, advance `hw_ptr`, report elapsed periods, and requeue requests. Playback completions compute packet size from sample rate, endpoint interval, sample size, channel count, and accumulated fractional residue. Capture may also maintain an IN feedback endpoint using `u_audio_set_fback_frequency()`.

## Dependencies
The file depends on USB composite endpoint APIs, `config_ep_by_speed()`, USB Audio definitions, ALSA core/PCM/control/TLV APIs, kernel allocation helpers, spinlocks, and `u_audio.h`/`uac_common.h` configuration data supplied by UAC function drivers.

## Integration Points
UAC1 and UAC2 function drivers embed `struct g_audio`, fill `struct uac_params`, assign endpoints/max packet sizes, optionally provide a `notify()` callback for USB control changes, call `g_audio_setup()` at bind time, and call the stream helpers when alternate settings enable or disable audio streaming.

## Risks
Endpoint-start failure paths after partial setup are delicate; the feedback endpoint setup path has TODO comments for cleaning up the OUT endpoint on later failures. Request buffers are indexed by `ep->maxpacket` and preallocated maximum packet sizes, so descriptor/maxpacket mismatches can corrupt stream behavior. The shared `u_audio_controls` templates have names filled before each `snd_ctl_new1()` call, so future concurrent setup changes would need care. Rate lists are zero-terminated and must contain the initial/default rate.

## Test and Build Signals
Build coverage requires ALSA, USB gadget composite, and USB Audio headers. Runtime signals include successful ALSA card registration, visible PCM streams only for nonzero channel masks, correct period elapsed notifications during capture/playback, valid feedback values at full/high/super speed, mixer notifications on mute/volume changes, and clean start/stop without leaked or stuck endpoint requests.
