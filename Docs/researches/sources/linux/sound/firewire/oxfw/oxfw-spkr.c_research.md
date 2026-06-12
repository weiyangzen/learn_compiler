# Research: sources/linux/sound/firewire/oxfw/oxfw-spkr.c

## Purpose
This file adds ALSA mixer controls for legacy OXFW speaker devices, preserving compatibility with older FireWire speaker support.

## Important APIs/Data Structures
The exported API is `snd_oxfw_add_spkr()`. The private `struct fw_spkr` stores mute state, per-channel volume, min/max volume, mixer-channel count, and AV/C feature block IDs. ALSA controls expose `PCM Playback Switch` and `PCM Playback Volume`.

## Control Flow
AV/C helper functions send function-block mute and volume read/write commands via FCP. Initialization allocates speaker state, chooses one-channel LaCie or six-channel Griffin behavior, reads min/max/current controls from the device, then registers ALSA controls. Control get callbacks read cached state; put callbacks validate requested values, issue AV/C writes for changed channels, and update the cache.

## Dependencies
The file depends on ALSA control APIs, OXFW card state, AV/C FCP transactions, and FireWire unit access.

## Integration Points
`oxfw.c` calls this from quirk detection for Griffin and LaCie speaker IDs. The allocated state is stored in `oxfw->spec`, so it is mutually exclusive with other special per-device state such as SCS.1x.

## Risks
Volume channel mapping is hard-coded for six-channel devices. The all-channel write optimization assumes the device accepts channel zero as master/all-channel control. Cached mixer values can become stale if hardware changes outside the driver.

## Test/Build Signals
Build coverage is through OXFW. Runtime signals include mixer controls appearing for Griffin/LaCie devices, successful mute/volume readback, and correct channel ordering.
