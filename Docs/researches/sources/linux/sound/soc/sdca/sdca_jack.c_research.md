# Research: sources/linux/sound/soc/sdca/sdca_jack.c

## Purpose
This file implements SDCA jack event processing for group-entity detected-mode interrupts. It updates the selected-mode control/DAPM mux when the device detects a jack mode and reports the resulting jack type to an attached ASoC jack.

## Important APIs/Data Structures
Exported APIs are `sdca_jack_process()`, `sdca_jack_alloc_state()`, `sdca_jack_set_jack()`, and `sdca_jack_report()`. Per-jack state is `struct jack_state` stored in `sdca_interrupt->priv`, including the ASoC jack pointer and cached selected-mode kcontrol.

## Control Flow
`sdca_jack_alloc_state()` allocates private state for a detected-mode interrupt. `sdca_jack_set_jack()` attaches a machine driver's `snd_soc_jack` to all registered detected-mode interrupts and immediately reports initial state.

On interrupt, `sdca_jack_process()` locks the card control list, finds the generated "<entity> Selected Mode" control if not cached, reads the detected-mode control, rereads selected mode from hardware for unknown/in-progress states, then either updates the DAPM enum control and notifies ALSA or writes selected mode directly when no control exists. It then calls `sdca_jack_report()`.

`sdca_jack_report()` reads selected mode, maps it through the selected-mode range to a terminal type, converts terminal type to `SND_JACK_*` bits, and calls `snd_soc_jack_report()`.

## Dependencies
The file depends on ASoC component/card/jack APIs, ALSA control locking, regmap, SoundWire SDCA register macros, parser range helpers, and interrupt metadata populated by `sdca_interrupts.c`.

## Integration Points
`sdca_interrupts.c` allocates jack state and dispatches GE detected-mode IRQs here. `sdca_class_function.c` exposes `set_jack` for UAJ/RJ functions so machine drivers can attach an ASoC jack. `sdca_asoc.c` creates the selected-mode enum control that this file updates.

## Risks
If no ASoC jack is attached, `sdca_jack_report()` dereferences `jack_state->jack`; current flow calls report from `sdca_jack_set_jack()` after attachment, but interrupt timing must ensure jack state is ready. Mapping relies on selected-mode ranges being valid and terminal type names/indices matching firmware data. Control lookup by formatted name can fail if generated naming changes.

## Test/Build Signals
Build with SDCA IRQ/jack support. Runtime signals include detected-mode IRQ handling, ALSA control value notifications, DAPM route changes for selected mode, and correct `SND_JACK_HEADSET`, headphone, microphone, line-in, or line-out reports.
