# Research: sources/linux/sound/soc/soc-link.c

## Purpose
`soc-link.c` centralizes calls into `struct snd_soc_dai_link` callbacks for PCM and compressed streams. It adds consistent error reporting and small state marks that allow rollback paths to call only callbacks that previously completed.

## Important APIs/Data Structures
- `snd_soc_link_init()` and `snd_soc_link_exit()` wrap `dai_link->init` and `dai_link->exit`.
- `snd_soc_link_startup()`, `snd_soc_link_shutdown()`, `snd_soc_link_hw_params()`, `snd_soc_link_hw_free()`, `snd_soc_link_prepare()`, and `snd_soc_link_trigger()` wrap PCM link operations.
- `snd_soc_link_be_hw_params_fixup()` wraps backend parameter fixup for DPCM BE links.
- `snd_soc_link_compr_startup()`, `snd_soc_link_compr_shutdown()`, and `snd_soc_link_compr_set_params()` wrap compressed-stream callbacks.
- Runtime mark fields such as `mark_startup`, `mark_hw_params`, `mark_trigger`, and `mark_compr_startup` track successful phases.

## Control Flow
Each wrapper checks whether the relevant callback exists, calls it if present, and returns through `snd_soc_ret()` with link-aware context. Startup and hw_params mark the substream only on success. Shutdown and hw_free can run in rollback mode; in that mode they first verify that the corresponding mark matches the current substream.

Trigger handling dispatches START, RESUME, and PAUSE_RELEASE as forward operations, then marks trigger success. STOP, SUSPEND, and PAUSE_PUSH optionally skip rollback if no trigger mark exists, call the link trigger callback, and clear a mark. Compressed-stream wrappers mirror the same startup/shutdown marking pattern for `compr_ops`.

## Dependencies
- ASoC runtime and DAI link definitions from `<sound/soc.h>`.
- Link-specific callback definitions from `<sound/soc-link.h>`.
- ALSA PCM trigger command constants and compressed-stream types.

## Integration Points
- `soc-pcm.c` calls these wrappers during PCM open, hw_params, prepare, trigger, hw_free, and close.
- DPCM backend parameter negotiation calls `snd_soc_link_be_hw_params_fixup()`.
- Compressed ASoC code can call the exported compressed wrappers to keep behavior aligned with PCM lifecycle handling.
- Machine drivers provide the actual `dai_link->ops`, `dai_link->compr_ops`, and link init/fixup callbacks.

## Risks
- Correct rollback depends on mark fields being maintained consistently by the wrappers.
- Trigger stop handling clears `mark_startup` rather than the trigger mark in this file as written, so trigger rollback behavior deserves close review with callers.
- Optional callbacks mean missing machine-driver operations are silently treated as success.
- Link marks store one substream or compressed stream pointer per phase, so unusual concurrent use of the same runtime phase can expose limitations.

## Test/Build Signals
- Build signals are ordinary ASoC core compilation plus compressed-audio users for the exported compressed wrappers.
- Runtime validation should exercise callback ordering, error rollback after failed startup/hw_params/trigger, and absent-callback behavior.
- Logs from `snd_soc_ret()` include the wrapper function and DAI link name, which helps identify failing machine callbacks.
