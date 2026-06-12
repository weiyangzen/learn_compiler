# Research: sources/linux/sound/firewire/isight.c

## Purpose

Implements the Apple iSight FireWire audio capture driver, including a fixed 48 kHz stereo PCM capture device, isochronous receive context, sample loss handling, and microphone gain/mute controls.

## Important APIs and Data Structures

Central structures are `struct isight` and `struct audio_payload`. Important functions include `isight_probe()`, `isight_start_streaming()`, `isight_packet()`, PCM open/close/hw_params/hw_free/prepare/trigger/pointer callbacks, mixer control callbacks, and bus-reset/remove handlers.

## Control Flow

Probe finds the audio unit base, initializes ISO resources, creates PCM and mixer controls, and registers the card. Prepare resets pointers and starts streaming: program sample rate, allocate an ISO channel, write tx config, enable audio, create/queue/start a receive context. Packet callback validates payload signature, copies samples, fills gaps with silence or aborts on large drops, then requeues the packet buffer.

## Dependencies

Depends on `snd_fw_transaction()`, `fw_iso_resources_*`, `iso_packets_buffer_*`, FireWire ISO context APIs, and ALSA PCM/control core.

## Integration Points

This standalone driver integrates directly with FireWire hotplug and ALSA capture/mixer interfaces rather than the AM824 domain helpers used by other FireWire audio drivers.

## Risks

Only 48 kHz stereo S16_BE capture is supported. Packet length/signature validation silently drops malformed packets. Bus-reset resource update failure aborts PCM and stops streaming. `isight_create_mixer()` must handle control allocation failures carefully.

## Test and Build Signals

Signals include card creation for Apple iSight audio units, successful ISO packet flow, stable pointer/period callbacks, xrun on unrecoverable drop, working gain/mute controls, and stream stop/restart across bus reset.
