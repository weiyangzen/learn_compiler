# Research: sources/linux/sound/pci/au88x0/au88x0_mixer.c

## Purpose
`au88x0_mixer.c` creates the ALSA AC97 mixer for Vortex cards and wires AC97 register access to the core codec callbacks. It also detects quad-capable codec support and removes mono master controls that the driver does not want to expose.

## Important APIs/Data Structures
The file defines `remove_ctl` and `snd_vortex_mixer`. `snd_vortex_mixer` creates an `snd_ac97_bus` with `.write = vortex_codec_write` and `.read = vortex_codec_read`, initializes `struct snd_ac97_template`, and stores the resulting codec in `vortex->codec`.

## Control Flow
Mixer setup creates the AC97 bus, zeroes the template, assigns `vortex` as codec private data, disables AC97 SPDIF via `AC97_SCAP_NO_SPDIF`, and calls `snd_ac97_mixer`. After mixer creation, it sets `vortex->isquad` from `codec->ext_id & 0x80` when a codec exists. It then removes `Master Mono Playback Volume` and `Master Mono Playback Switch`.

## Dependencies
The file depends on `au88x0.h`, ALSA core and AC97 APIs, and the codec accessors implemented in `au88x0_core.c`.

## Integration Points
The main Vortex card setup calls `snd_vortex_mixer` to expose mixer controls before PCM devices depend on `VORTEX_IS_QUAD(vortex)`. `vortex_core.c` supplies the MMIO-backed AC97 read/write functions used by the AC97 bus.

## Risks
`remove_ctl` ignores missing-control errors, which is acceptable for optional AC97 controls but can hide unexpected naming changes. Quad detection is tied to a raw `ext_id` bit. If `snd_ac97_mixer` fails after partial bus creation, cleanup relies on ALSA card lifetime management.

## Test/Build Signals
Build signals are successful linkage with AC97 support. Runtime signals include an ALSA mixer with AC97 controls, no exposed master mono controls, correct quad/stereo channel behavior in PCM constraints, and working codec read/write without busy timeouts from `au88x0_core.c`.
