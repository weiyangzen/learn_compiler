# Research: sources/linux/sound/drivers/pcsp/pcsp_mixer.c

## Purpose

`pcsp_mixer.c` implements ALSA mixer controls for the PC speaker driver. It exposes playback enable, base frequency/treble selection, and legacy beep routing as `snd_kcontrol` entries attached to the PC speaker card.

## Important APIs and Data Structures

- `snd_pcsp_new_mixer(struct snd_pcsp *chip, int nopcm)` is the exported setup entry used by the PC speaker card initialization.
- `snd_pcsp_controls_pcm[]` contains `"Master Playback Switch"` and `"BaseFRQ Playback Volume"` when PCM is enabled.
- `snd_pcsp_controls_spkr[]` contains `"Beep Playback Switch"` for pcspkr beep control.
- `PCSP_MIXER_CONTROL()` builds `struct snd_kcontrol_new` records with shared `.info`, `.get`, and `.put` callback naming.
- Control callbacks operate on `struct snd_pcsp` fields: `enable`, `treble`, `max_treble`, `pcspkr`, and `card`.

## Control Flow

Mixer creation starts in `snd_pcsp_new_mixer()`. If `nopcm` is false, it registers the PCM playback controls, then always registers the speaker beep control, and finally sets `card->mixername` to `"PC-Speaker"`.

Each control follows the ALSA control callback pattern. The info callback describes the value type and range, the get callback copies the current `struct snd_pcsp` field to userspace, and the put callback updates the field only when the submitted value differs, returning `1` to signal a change. The treble info callback presents an enumerated list whose labels are calculated from `PCSP_CALC_RATE()`.

## Dependencies

The file depends on ALSA core/control APIs from `<sound/core.h>` and `<sound/control.h>`, and on local PC speaker definitions in `pcsp.h`. It relies on `snd_ctl_add()`, `snd_ctl_new1()`, `snd_kcontrol_chip()`, `ARRAY_SIZE()`, and PC speaker rate macros from the local driver.

## Integration Points

The mixer controls are consumed by ALSA control userspace such as `alsamixer` and by the PC speaker PCM/beep implementation through the fields stored in `struct snd_pcsp`. The `nopcm` argument lets the card omit PCM-only controls when PCM playback is not registered.

## Risks

The put callbacks do not clamp boolean or treble values beyond the advertised control ranges, so correctness depends on ALSA control validation and userspace respecting the info callbacks. The treble value directly affects the calculated PC speaker rate; an inconsistent `max_treble` or rate macro could expose invalid labels or hardware timing. There is no explicit locking in this file, so field updates rely on the wider driver's tolerance for simple scalar control changes.

## Test and Build Signals

Build coverage requires the PC speaker driver to compile with `pcsp.h` definitions available. Runtime signals include successful creation of the `"PC-Speaker"` mixer, visibility of the expected controls, correct omission of PCM controls when `nopcm` is true, changed return values from mixer writes, and audible or state-visible response when toggling playback, base frequency, and beep routing.
