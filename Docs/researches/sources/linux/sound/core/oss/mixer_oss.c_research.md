# Research: sources/linux/sound/core/oss/mixer_oss.c

## Purpose
This file implements OSS mixer emulation on top of ALSA mixer controls. It registers OSS mixer devices, maps OSS mixer slots to ALSA kcontrols, handles legacy mixer ioctls, and exposes a proc interface for remapping slots.

## Important APIs/Data Structures
Important structures are `snd_mixer_oss`, `snd_mixer_oss_file`, `snd_mixer_oss_slot`, internal `struct slot`, and `snd_mixer_oss_assign_table`. Main entry points include `snd_mixer_oss_open()`, `snd_mixer_oss_ioctl1()`, `snd_mixer_oss_ioctl_card()`, `snd_mixer_oss_build()`, and the `snd_mixer_oss_notify_handler()` registered through `snd_mixer_oss_notify_callback`.

## Control Flow
On card registration, the notify handler allocates a mixer, registers an OSS mixer minor, initializes slots, builds default ALSA-control mappings, and creates `/proc/asound/cardN/oss_mixer`. Open resolves the OSS minor to a card, adds the file to card monitoring, allocates per-file state, and pins the module. Ioctls answer mixer info/caps/masks, read/write recording source, and read/write volume slots. Slot build probes ALSA control names such as `Master`, `PCM`, `Capture`, and derived switch/route/volume names, then installs get/put callbacks. Proc writes can replace or remove mappings.

## Dependencies
It depends on ALSA control lookup/get/put/notify, OSS minor registration, card file monitoring, proc info helpers, and OSS soundcard ioctl definitions.

## Integration Points
`init.c` calls the OSS notify callback on card register, disconnect, and free. `info_oss.c` receives mixer names for sndstat. ALSA kcontrols are the backing store for every OSS slot operation.

## Risks
Name-based mapping is heuristic and sensitive to driver control naming. Proc remapping allocates dynamic assignment tables that must be freed through slot cleanup. Volume conversion caches old OSS values to reduce rounding drift. Recording source can be represented as per-slot switches/routes or a global `Capture Source` enum, so both paths must remain consistent. Locking combines mixer mutexes with card control rwsems.

## Test/Build Signals
Build requires `CONFIG_SND_MIXER_OSS`; compat ioctl uses `CONFIG_COMPAT`. Runtime validation includes `/dev/mixer` ioctls, `/proc/asound/cardN/oss_mixer` read/write, OSS sndstat mixer entries, hot-unplug with open mixer files, and correct changes reflected in ALSA controls.
