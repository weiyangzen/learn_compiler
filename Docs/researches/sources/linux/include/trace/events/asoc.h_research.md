# Research: sources/linux/include/trace/events/asoc.h

## Purpose
This header defines the `asoc` trace system for ALSA System-on-Chip Dynamic Audio Power Management and jack notifications. It helps observe DAPM graph walks, widget/path state, bias changes, and jack IRQ/report activity.

## Important APIs/Data Structures
It defines helper macros `DAPM_DIRECT` and `DAPM_ARROW()`, exports `SND_SOC_DAPM_DIR_OUT`, and declares event classes for DAPM context, card-level events, and widgets. Tracepoints include bias start/done, DAPM start/done, widget power/event transitions, `snd_soc_dapm_walk_done`, `snd_soc_dapm_path`, `snd_soc_dapm_connected`, `snd_soc_jack_irq`, `snd_soc_jack_report`, and `snd_soc_jack_notify`.

## Control Flow
Trace calls snapshot card/component names, widget names, path connectivity, graph direction, DAPM statistics, stream direction, jack ids, masks, and values. The path event formats graph direction with arrows and marks connected paths.

## Dependencies
It includes `linux/ktime.h`, `linux/tracepoint.h`, `sound/jack.h`, and `sound/pcm.h`, and references ASoC structures such as `snd_soc_card`, `snd_soc_dapm_widget`, `snd_soc_dapm_path`, and `snd_soc_jack`.

## Integration Points
ASoC core code can expose power graph decisions and jack state changes through `asoc:*`, useful for debugging audio routing and power sequencing.

## Risks
The path event casts a path node pointer through `long` into an `int` field for truth testing, which is only used as a boolean-like marker but is awkward. Callers must pass valid DAPM objects whose names remain accessible during assignment.

## Test/Build Signals
Signals include correct DAPM enum export, event generation with sound headers, and runtime traces showing card/component names, widget path arrows, jack masks, and DAPM walk counters.
