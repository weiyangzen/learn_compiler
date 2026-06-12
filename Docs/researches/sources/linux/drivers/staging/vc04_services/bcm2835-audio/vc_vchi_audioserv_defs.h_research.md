# Research: sources/linux/drivers/staging/vc04_services/bcm2835-audio/vc_vchi_audioserv_defs.h

## Purpose
`vc_vchi_audioserv_defs.h` defines the host-to-VideoCore audio service message protocol used by the BCM2835 VCHIQ audio driver. It provides protocol versions, write cookies, message type IDs, payload structures, and the union message wrapper.

## Important APIs/Data Structures
The file defines `VC_AUDIOSERV_MIN_VER`, `VC_AUDIOSERV_VER`, `VC_AUDIO_WRITE_COOKIE1`, and `VC_AUDIO_WRITE_COOKIE2`. `enum vc_audio_msg_type` identifies result, complete, config, control, open, close, start, stop, and write messages. Payload structures include `vc_audio_config`, `vc_audio_control`, `vc_audio_stop`, `vc_audio_write`, `vc_audio_result`, `vc_audio_complete`, and wrapper `struct vc_audio_msg`.

## Control Flow
There is no executable control flow. Runtime flow is protocol-driven: `bcm2835-vchiq.c` fills a `vc_audio_msg`, queues it to the `AUDS` service, and interprets callback messages based on `type`. Result messages complete synchronous requests, while complete messages acknowledge consumed audio data.

## Dependencies
The header depends on fixed-width kernel types and `VCHIQ_MAKE_FOURCC()` for cookie creation. It is included by `bcm2835-vchiq.c`.

## Integration Points
`bcm2835_audio_set_params()` uses `vc_audio_config`; `bcm2835_audio_set_ctls()` uses `vc_audio_control`; start/stop/open/close functions use simple message types; `bcm2835_audio_write()` uses `vc_audio_write`; callback handling checks `vc_audio_result` and `vc_audio_complete`.

## Risks
This header is an ABI contract with VideoCore firmware. Field size, ordering, version values, and cookies must match firmware expectations. The write-completion cookie check protects against unexpected completion messages, but a protocol mismatch can still manifest as timeouts or broken playback.

## Test/Build Signals
Build validation ensures message structures are visible to the VCHIQ transport. Runtime validation includes successful peer negotiation, accepted config/control/open/start/stop/write messages, result callbacks with zero success status, and completion callbacks with matching cookies.
