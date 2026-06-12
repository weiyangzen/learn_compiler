# Research: sources/linux/sound/pci/mixart/mixart_mixer.c

## Purpose
This file implements ALSA mixer controls for miXart cards. It maps ALSA control reads/writes to cached per-card mixer fields and firmware messages for analog physical I/O levels, digital playback/capture stream levels, playback switches, and analog monitoring controls.

## Important APIs and Data Structures
The exported APIs are `mixart_update_playback_stream_level()`, `mixart_update_capture_stream_level()`, and `snd_mixart_create_mixer()`. The file contains two 256-entry hardware gain tables, `mixart_analog_level` and `mixart_digital_level`, represented as firmware float bit patterns.

Control templates include analog volume, analog playback switch, PCM/AES digital volume, PCM/AES playback switch, monitoring volume, and monitoring switch. The control callbacks use cached arrays in `struct snd_mixart`: analog playback/capture volumes and active flags, digital playback/capture volumes and active flags, and monitoring volume/active flags.

## Control Flow
Analog volume controls validate the requested range, update cached state under `mixer_mutex`, and call `mixart_update_analog_audio_level()`, which sends `MSG_PHYSICALIO_SET_LEVEL` to the analog physical input or output UID.

Digital playback volume and switch controls update the relevant stream cache, then call `mixart_update_playback_stream_level()`. That helper chooses analog or AES output pipe, skips undefined pipes, constructs `MSG_STREAM_SET_OUT_STREAM_LEVEL`, applies mute by using the minimum digital level, and sends the firmware request. Digital capture controls call `mixart_update_capture_stream_level()`, which sends `MSG_STREAM_SET_IN_AUDIO_LEVEL` for left/right connectors on the input pipe.

Monitoring controls allocate analog playback and capture pipes on first enable, send `MSG_CONNECTOR_SET_OUT_AUDIO_LEVEL` per channel, and release monitoring pipe references when disabled. `snd_mixart_create_mixer()` iterates over all cards, adds the appropriate ALSA controls, adds AES controls only when the board type is AES, and programs initial analog levels.

## Dependencies
This file depends on Linux time/interrupt/init/mutex APIs, ALSA core/control/TLV APIs, and local `mixart.h`, `mixart_core.h`, `mixart_hwdep.h`, and `mixart_mixer.h`. It depends on mailbox send functions from `mixart_core.c` and pipe-reference helpers from `mixart.c`.

## Integration Points
`mixart_hwdep.c` calls `snd_mixart_create_mixer()` after firmware setup and connector enumeration. `mixart.c` calls the exported stream-level update functions during `hw_params` so newly configured streams inherit current mixer settings. ALSA control operations call this file's callbacks in response to userspace mixer changes.

## Risks
Firmware level updates are skipped when a pipe is undefined, so cached values may differ from hardware until the next stream setup path reapplies them. Monitoring volume put stores `!!value`, which collapses integer volume requests to 0 or 1 before updating firmware; this is a suspicious behavior compared with the digital volume controls. AES controls depend entirely on `mgr->board_type`. The mixer state is per-card but the mutex is per-manager, avoiding concurrent firmware changes at the cost of broad serialization.

## Test and Build Signals
Build signals include successful linkage of the exported mixer functions. Runtime signals include visible ALSA controls on each card, AES controls only on AES hardware, successful volume/switch updates without firmware status errors, stream `hw_params` applying cached digital levels, and monitoring enabling/disabling pipes without leaking references.
