# Research: sources/linux/include/sound/sdca_jack.h

## Purpose
This header declares SDCA jack support for reporting SDCA jack-related control changes through ASoC jack and ALSA control objects.

## Important APIs and Data Structures
`struct jack_state` keeps the ALSA `snd_kcontrol` and ASoC `snd_soc_jack` associated with an SDCA interrupt. APIs include `sdca_jack_alloc_state()`, `sdca_jack_process()`, `sdca_jack_set_jack()`, and `sdca_jack_report()`.

## Control Flow
Code handling SDCA jack-capable entities allocates per-interrupt jack state, associates an ASoC jack with the SDCA interrupt collection, processes incoming interrupt state, and reports the resulting jack status. The state object lets repeated interrupts reuse the same ALSA control and ASoC jack references.

## Dependencies
The header depends on SDCA interrupt objects, ALSA controls, and ASoC jack support. It is closely tied to `sdca_interrupts.h` and to the SDCA function model that identifies jack terminal/control entities.

## Integration Points
It integrates SDCA Universal Audio Jack, retaskable jack, and simple jack function data with the standard ASoC jack reporting path. The APIs are expected to be called from SDCA component setup and interrupt handlers.

## Risks
The header forward-declares `struct sdca_interrupt_info` in a prototype without declaring it locally, so include order must provide that type at call sites. Jack reporting correctness depends on the interrupt being associated with the correct SDCA control and on `jack_state` lifetime matching the interrupt lifetime.

## Test and Build Signals
Build signals include SDCA jack users compiling with the SDCA interrupt header included. Runtime signals include ASoC jack creation, state updates on plug/unplug interrupts, matching ALSA control state, and no stale jack pointers after component removal.
