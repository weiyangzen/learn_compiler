# Research: sources/linux/sound/soc/soc-card.c

## Purpose
This file centralizes ASoC card-level helper wrappers: control lookup, jack creation, lifecycle callbacks, bias callbacks, and dynamic DAI-link add/remove hooks.

## Important APIs/Data Structures
- `soc_card_ret()` wraps return-value logging through `snd_soc_ret()`.
- `snd_soc_card_get_kcontrol()` looks up mixer controls by name on the ALSA card.
- `jack_new()` initializes `struct snd_soc_jack` internals and calls `snd_jack_new()`.
- Exported APIs include `snd_soc_card_jack_new()`, `snd_soc_card_jack_new_pins()`, `snd_soc_card_add_dai_link()`, and `snd_soc_card_remove_dai_link()`.
- Lifecycle helpers include probe, late probe, remove, suspend/resume pre/post, control fixup, and bias-level wrappers.

## Control Flow
Jack creation initializes mutex/list/notifier fields, creates the ALSA jack, and optionally attaches pins. Probe and late-probe call card callbacks when present and manage `card->probed` so remove only runs after successful probing. Suspend/resume and bias helpers call optional card callbacks and normalize return logging. DAI-link add/remove wrappers call card hooks if provided.

## Dependencies
Depends on ASoC card/jack core, ALSA control lookup, lockdep/rwsem headers, and exported jack APIs used by SoundWire helper files.

## Integration Points
Many listed SoundWire helpers call `snd_soc_card_jack_new_pins()`. `soc-card-test.c` validates `snd_soc_card_get_kcontrol()`. Component-level control lookup in `soc-component.c` delegates to this file.

## Risks
`snd_soc_card_get_kcontrol()` returns NULL for NULL names but otherwise depends on exact mixer naming. `snd_soc_card_jack_new_pins()` may leave a created jack without pins if pin addition fails. Callback wrappers preserve driver return values, so card-specific callbacks must handle partial probe/remove state correctly.

## Test/Build Signals
Direct KUnit coverage exists in `soc-card-test.c` for control lookup. Runtime signals include clean jack creation for users such as SoundWire headset helpers and correct probe/remove callback ordering around `card->probed`.
