# Research: sources/linux/drivers/staging/greybus/audio_helper.h

## Purpose
`audio_helper.h` declares the Greybus audio ALSA helper functions used by the codec module to link and remove dynamically registered DAPM controls.

## Important APIs/data structures
- Declares `gbaudio_dapm_link_component_dai_widgets()`.
- Declares `gbaudio_dapm_free_controls()`.
- Declares `gbaudio_remove_component_controls()`.
- Function parameters use ALSA SoC card, DAPM context/widget, component, and control structures.

## Control flow
The header does not execute logic. `audio_codec.c` includes it and calls the helpers during module registration and unregistration; `audio_helper.c` implements them.

## Dependencies
Depends on includers having ALSA SoC types available. It uses include guards and avoids broader Greybus-specific data structures.

## Integration points
This header is the narrow boundary between the Greybus codec orchestration and the ALSA cleanup/link helper implementation.

## Risks
Prototype compatibility must track ALSA API changes. Because the helper implementation touches DAPM internals, consumers relying on this header inherit that maintenance risk.

## Test/build signals
Build success of `audio_codec.c` and `audio_helper.c` confirms the declarations match. Runtime signals are dynamic topology registration/unregistration paths that call these helpers.
