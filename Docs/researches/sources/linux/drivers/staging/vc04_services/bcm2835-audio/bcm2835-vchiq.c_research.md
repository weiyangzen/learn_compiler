# Research: sources/linux/drivers/staging/vc04_services/bcm2835-audio/bcm2835-vchiq.c

## Purpose
`bcm2835-vchiq.c` implements the transport between ALSA stream logic and Raspberry Pi VideoCore firmware. It opens the `AUDS` VCHIQ service, sends audio control/config/start/stop/write messages, handles result and completion callbacks, and manages per-stream service lifetime.

## Important APIs/Data Structures
The private `struct bcm2835_audio_instance` stores device, VCHIQ service handle, completion, mutex, associated ALSA stream, result, negotiated max packet size, and peer version. Public functions include `bcm2835_new_vchi_ctx()`, `bcm2835_free_vchi_ctx()`, `bcm2835_audio_open()`, `bcm2835_audio_close()`, `bcm2835_audio_set_ctls()`, `bcm2835_audio_set_params()`, `bcm2835_audio_start()`, `bcm2835_audio_stop()`, `bcm2835_audio_drain()`, and `bcm2835_audio_write()`.

## Control Flow
Context creation initializes and connects a VCHIQ instance from parent driver management state. Stream open allocates an audio instance, opens the `AUDS` service, sends an open message, reads peer version, and chooses bulk versus packetized writes. Synchronous messages initialize a completion, queue a kernel message, and wait up to 10 seconds for a result callback. Write sends a `VC_AUDIO_MSG_TYPE_WRITE` header, then transfers audio data through VCHIQ bulk or chunked kernel messages. Callback handling completes synchronous requests or advances ALSA playback FIFO on completion messages.

## Dependencies
The file depends on VCHIQ ARM APIs, VCHIQ service callbacks, kernel completions and mutexes, `bcm2835.h`, and `vc_vchi_audioserv_defs.h`. ALSA progress integration depends on `bcm2835_playback_fifo()` from `bcm2835-pcm.c`.

## Integration Points
`bcm2835.c` creates and stores a `bcm2835_vchi_ctx` as devres. `bcm2835-pcm.c` calls open/close/config/start/stop/write functions from ALSA PCM callbacks. `bcm2835-ctl.c` causes `bcm2835_audio_set_ctls()` to send volume and route updates.

## Risks
Synchronous message timeout is fixed at 10 seconds and returns transport-level errors without detailed firmware status. `bcm2835_audio_drain()` is marked FIXME. Write status is checked after bulk or packetized transfer, but packetized mode overwrites `status` on each chunk and only final status is considered. Service locking wraps both message and data transfer, so slow firmware interactions hold `vchi_mutex`.

## Test/Build Signals
Build validation requires current VCHIQ APIs and message definitions. Runtime validation includes VCHIQ service open/close, peer-version negotiation, successful control/config/start/stop/write messages, completion callbacks with valid cookies, and audio playback progress reaching ALSA period notifications.
