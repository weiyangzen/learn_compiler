# Research: sources/linux/sound/core/sound_oss.c

## Purpose
`sound_oss.c` manages legacy OSS-compatible sound minor registration for ALSA. It maps OSS device types to kernel minor numbers, registers/unregisters legacy sound special devices, and exposes OSS minor lookup and proc listing.

## Important APIs/Data Structures
Exports are `snd_lookup_oss_minor_data()`, `snd_register_oss_device()`, and `snd_unregister_oss_device()`. Static state includes `snd_oss_minors[256]` and `sound_oss_mutex`. `snd_oss_kernel_minor()` maps OSS mixer, sequencer, music, PCM, MIDI, DMFM, and sndstat types to minors.

## Control Flow
Registration computes the primary OSS minor, allocates a `snd_minor`, stores it, registers the primary special device, and for PCM/MIDI aliases also registers a secondary tracking minor. Failure unwinds both registrations and clears the minor table. Unregister clears primary and alias table entries, calls `unregister_sound_special()` outside the table update sequence, and frees metadata.

## Dependencies
The file depends on ALSA core/minor/info helpers, legacy `<linux/sound.h>` registration APIs, card device links, and procfs when enabled.

## Integration Points
ALSA OSS emulation components use these APIs to expose legacy `/dev/sndstat`, mixer, PCM, MIDI, and sequencer interfaces. Lookup mirrors `sound.c` by returning private data and taking a card reference when applicable.

## Risks
Only cards below the OSS minor device limit are registered; higher card numbers are silently ignored. Alias minors share one `snd_minor` object, so unregister must clear both entries before freeing. The comment notes unregistering outside `sound_oss_mutex` to avoid deadlock, making ordering important.

## Test/Build Signals
Runtime signals include successful legacy special-device registration, correct alias minors for PCM and MIDI, proper lookup/refcount behavior, clean unregister without deadlock, and OSS `/proc` device listing when procfs support is enabled.
