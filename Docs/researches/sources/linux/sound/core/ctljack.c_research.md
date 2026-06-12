# Research: sources/linux/sound/core/ctljack.c

## Purpose
This file provides helper functions for ALSA jack-detection kcontrols. It creates read-only boolean card controls named after jacks and reports state changes through normal ALSA control notifications.

## Important APIs/Data Structures
The main APIs are `snd_kctl_jack_new()` and `snd_kctl_jack_report()`. `jack_detect_kctl` is the template `snd_kcontrol_new`, using `snd_ctl_boolean_mono_info` for metadata and `jack_detect_kctl_get()` to return `kcontrol->private_value`.

## Control Flow
`snd_kctl_jack_new()` allocates a kcontrol from the template, generates a name by appending `" Jack"` unless already present, finds an unused index for that name on the card, and initializes the private value to unplugged. `snd_kctl_jack_report()` compares the new boolean status with `private_value`; only changes update the value and call `snd_ctl_notify()`.

## Dependencies
It depends on ALSA control allocation, lookup, and notification helpers. It uses `snd_ctl_find_id()` to avoid name/index collisions and standard string helpers for safe name generation.

## Integration Points
`jack.c` uses these helpers to expose jack status through ALSA controls. Driver jack users indirectly get these controls when creating jacks with an initial kcontrol or adding new jack kcontrols.

## Risks
The control stores status in `private_value`, so any future use of that field must remain compatible. The index search resets `numid` during lookup; removing that detail would cause repeated self-matches or false collisions. Long names are truncated by the kcontrol id buffer.

## Test/Build Signals
Build coverage comes with ALSA control and jack support. Runtime signals are visible in `amixer controls`: jack controls should appear with stable names and indices, and value notifications should fire only when the reported status changes.
