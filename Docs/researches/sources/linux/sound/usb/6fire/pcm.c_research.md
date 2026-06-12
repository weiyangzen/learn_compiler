# Research: sources/linux/sound/usb/6fire/pcm.c

## Purpose
Implements 6Fire ALSA PCM playback/capture over paired isochronous USB endpoints, including rate setup, stream start/stop, buffer copying, and period notifications.

## Important APIs/data structures
Exports `usb6fire_pcm_init`, `usb6fire_pcm_abort`, and `usb6fire_pcm_destroy`. Uses `struct pcm_runtime`, `pcm_substream`, `pcm_urb`, rate/packet-size tables, and ALSA `snd_pcm_ops`.

## Control flow
Open selects playback/capture channel limits. Prepare chooses the rate, asks control runtime to stop streaming, set rate/channels, restart streaming, then submits input URBs. Input URB completion copies capture samples, prepares the paired output URB to mirror received packet framing, fills playback samples/check bytes, submits output and requeues input. Trigger toggles active substreams; close stops streaming when both substreams close.

## Dependencies
Depends on ALSA PCM, USB isochronous URBs, local `chip`, `comm`, and `control` runtime callbacks.

## Integration points
Control runtime is required for clock/channel/streaming writes. Firmware endpoint max-packet values must match this file's packet-size tables.

## Risks
Streaming is duplex-coupled to inbound packet cadence. Packet-size, format pointer arithmetic, and 24/32-bit sample layout are fragile. Panic state forces XRUN and poisons URBs on abort. URB callbacks run atomic and rely on spinlocks for substream fields.

## Test/build signals
Signals include ALSA PCM creation, all six rates constrained correctly, successful duplex start wait, period elapsed callbacks, no `panic`, and clean disconnect poisoning all URBs.
