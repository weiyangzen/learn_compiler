# Research: sources/linux/sound/usb/card.h

## Purpose
`card.h` defines the central USB-audio streaming data structures shared by the clock, format, endpoint, PCM, and quirk layers. It is the structural contract for parsed audio formats, endpoint runtime state, substream state, stream containers, and optional platform callbacks.

## Important APIs/data structures
Key structures are `struct audioformat`, `struct snd_urb_ctx`, `struct snd_usb_endpoint`, `struct snd_usb_substream`, `struct snd_usb_stream`, and `struct snd_usb_platform_ops`. `audioformat` stores descriptor-derived capabilities such as ALSA format bits, channels, endpoint numbers, sync endpoint metadata, rate tables, protocol version, max packet size, channel maps, and DSD flags. `snd_usb_endpoint` owns URBs, packet sizing state, sync relationships, callback hooks, interface/clock refs, and current hw_params-derived settings. `snd_usb_substream` holds ALSA PCM linkage, data/sync endpoints, buffer positions, format list, and DSD DoP state.

## Control flow
This header has no executable flow, but it shapes control flow elsewhere: format parsing fills `audioformat`; PCM setup opens and configures `snd_usb_endpoint`; endpoint completion callbacks update `snd_usb_substream` positions and period notifications.

## Dependencies
The file relies on Linux list, USB URB, DMA, ALSA PCM, atomic, spinlock, and media-control types supplied by included users. It forward-declares USB-audio private types to avoid heavy include coupling.

## Integration points
`clock.c`, `format.c`, `endpoint.c`, `implicit.c`, and PCM code consume these fields directly. Sync and implicit-feedback handling use `sync_ep*`, `implicit_fb`, `sync_source`, `sync_sink`, and `ready_playback_urbs`.

## Risks
Many fields are shared across interrupt, PCM, and control paths, so locking discipline is critical. The large mutable endpoint structure mixes configuration, runtime, and hardware constraints; stale fields after close/reopen can cause incompatible stream setup.

## Test/build signals
Build issues usually surface as struct field mismatches across USB-audio modules. Runtime signals include endpoint open/close debug logs, URB submission failures, clock-rate mismatch messages, and ALSA PCM XRUN behavior.
