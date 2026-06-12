# Research: sources/linux/include/sound/soc-dapm.h

## Purpose
This header defines ASoC Dynamic Audio Power Management. It models audio widgets, routes, paths, controls, power events, bias levels, pins, supplies, and stream events so the ASoC core can power only the audio paths currently needed.

## Important APIs and Data Structures
Widget-construction macros cover codec, platform, path, stream, supply, regulator, clock, pinctrl, mixer, mux, ADC/DAC, AIF, and event widgets. Event and stream constants define PMU/PMD phases and stream start/stop/suspend/resume/pause operations. `enum snd_soc_bias_level`, `enum snd_soc_dapm_type`, and `enum snd_soc_dapm_direction` define DAPM state and graph semantics. Core structures include `snd_soc_dapm_route`, `snd_soc_dapm_path`, `snd_soc_dapm_widget`, `snd_soc_dapm_update`, `snd_soc_dapm_widget_list`, and stats/pinctrl helper structs. APIs allocate/init/free contexts, add/delete routes and widgets, update mixer/mux power, manage pins, query connected widgets, handle stream events, force bias levels, and map kcontrols back to DAPM objects.

## Control Flow
Drivers declare widgets and routes, then ASoC creates runtime widgets and paths in a card or component DAPM context. Mixer, mux, pin, and stream changes mark endpoints dirty, recalculate connected paths, apply register updates, and invoke widget events in the requested PMU/PMD phase order. Stream start/stop updates DAI widgets and triggers power synchronization.

## Dependencies
The header depends on Linux types, ALSA controls, topology dynamic objects, ASoC UAPI widget/link types, regulators, clocks, pinctrl, DAPM contexts, cards, components, DAIs, and PCM runtime structures.

## Integration Points
DAPM is used by codec drivers, machine drivers, topology-loaded objects, jack/pin controls, DPCM path walking, and ASoC PCM stream startup/shutdown. It also integrates with debugfs and device attributes for graph visibility.

## Risks
Widget and route names are string-matched, so naming mismatches silently break paths. Event handlers must match their event flags and return success only when power sequencing completed. Unlocked pin and sync helpers require the caller to hold the correct DAPM mutex. Supply, regulator, clock, and pinctrl widgets can affect external hardware state, so wrong event ordering can cause pops or missing power.

## Test and Build Signals
Build signals include codec, machine, topology, regulator, clock, and pinctrl users compiling. Runtime signals include correct DAPM graph creation, expected widget power transitions during stream and mixer changes, no lockdep warnings for DAPM mutex use, stable debugfs/sysfs graph output, and successful pin enable/disable plus bias-level transitions.
