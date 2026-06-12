# Research: sources/linux/sound/soc/soc-dai.c

## Purpose

`soc-dai.c` is the ASoC DAI operation wrapper layer. It exposes stable helper functions that call optional DAI driver callbacks, normalize return logging through `snd_soc_ret()`, maintain per-DAI lifecycle marks for rollback, track active stream counts, and provide PCM/compress operation dispatch across all DAIs in a runtime.

## Important APIs and Data Structures

- Clock/format configuration: `snd_soc_dai_set_sysclk()`, `snd_soc_dai_set_clkdiv()`, `snd_soc_dai_set_pll()`, `snd_soc_dai_set_bclk_ratio()`, `snd_soc_dai_get_fmt_max_priority()`, `snd_soc_dai_get_fmt()`, `snd_soc_dai_set_fmt()`.
- TDM and channel routing: `snd_soc_dai_set_tdm_slot()`, `snd_soc_dai_set_tdm_idle()`, `snd_soc_dai_set_channel_map()`, `snd_soc_dai_get_channel_map()`.
- PCM lifecycle helpers: `snd_soc_dai_startup()`, `snd_soc_dai_shutdown()`, `snd_soc_dai_hw_params()`, `snd_soc_dai_hw_free()`, `snd_soc_dai_prepare()`, `snd_soc_pcm_dai_prepare()`, `snd_soc_pcm_dai_trigger()`, `snd_soc_pcm_dai_delay()`.
- Probe/new/remove helpers: `snd_soc_pcm_dai_probe()`, `snd_soc_pcm_dai_remove()`, `snd_soc_pcm_dai_new()`.
- Stream state helpers: `snd_soc_dai_stream_valid()`, `snd_soc_dai_action()`, `snd_soc_dai_active()`, `snd_soc_dai_digital_mute()`, `snd_soc_dai_mute_is_ctrled_at_trigger()`.
- Compressed-audio helpers: `snd_soc_dai_compr_startup()`, `snd_soc_dai_compr_shutdown()`, `snd_soc_dai_compr_trigger()`, `snd_soc_dai_compr_set_params()`, `snd_soc_dai_compr_get_params()`, `snd_soc_dai_compr_ack()`, `snd_soc_dai_compr_pointer()`, metadata get/set helpers.
- Core structures are `struct snd_soc_dai`, `struct snd_soc_dai_driver`, `struct snd_soc_dai_ops`, DAI `cops`, `struct snd_soc_pcm_runtime`, PCM substreams, compressed streams, and DAI `stream[]` activity counters.

## Control Flow

Most public functions follow the same pattern: check that `dai->driver->ops` or `dai->driver->cops` exists, check that the requested callback exists, call it, and return through `soc_dai_ret()` so errors include the function and DAI name. Some wrappers fall back to component-level clock/PLL callbacks when DAI-specific callbacks are absent.

TDM slot setup first derives default TX/RX masks when masks are not provided. If the driver supplies `xlate_tdm_slot_mask`, that translation wins; otherwise the local default sets the low `slots` bits in both masks. The selected masks are cached into the DAI per stream before optional `set_tdm_slot()` is called.

PCM lifecycle calls mark successful phases. `snd_soc_dai_startup()` marks `mark_startup`, `snd_soc_dai_hw_params()` marks `mark_hw_params`, and trigger start/resume/pause-release marks `mark_trigger`. Shutdown, hw-free, and stop/suspend/pause-push accept a rollback flag and skip DAIs that were not marked for that substream. This makes partial failure unwinding safer across multi-DAI runtimes.

Runtime-level helpers iterate all DAIs in an `snd_soc_pcm_runtime`. Probe and remove are ordered by each DAI ops `probe_order` and `remove_order`. Prepare and trigger dispatch across all DAIs. Trigger start paths call `trigger`, optionally unmute DAIs whose mute is controlled at trigger time, and then mark trigger state. Trigger stop paths optionally mute first, call trigger, record the last error, and pop the mark.

Compressed-audio helpers mirror the PCM wrappers but dispatch through `dai->driver->cops` and track only compressed startup with `mark_compr_startup`.

## Dependencies

The file depends mainly on ASoC headers `sound/soc.h`, `sound/soc-dai.h`, and `sound/soc-link.h`, plus ALSA PCM/compress data structures included by those headers. It calls component-level clock/PLL helpers, DAI stream accessors/macros, runtime iteration macros, and `snd_soc_ret()` for error reporting. It is used by the core card bind path, PCM operations, DAPM DAI-link events, and DPCM paths outside this file.

## Integration Points

DAI driver authors integrate by populating `struct snd_soc_dai_ops` and optionally compressed ops. Machine/card code and PCM code call these wrappers rather than invoking callbacks directly. `soc-core.c` uses the format-priority helpers for automatic DAI format selection and uses probe/new/remove wrappers during card instantiation. `soc-dapm.c` calls DAI startup, hw_params, prepare, mute, hw_free, deactivate, and shutdown when powering codec-to-codec DAI-link widgets.

The stream activity integration is deliberately simple: `snd_soc_dai_action()` updates both the DAI stream active count and the parent component active count. This lets card PM and DAPM check whether a component or DAI is in active use.

## Risks

- Optional callback absence maps to different defaults: some wrappers return `-ENOTSUPP`, `-EOPNOTSUPP`, or `-EINVAL`, while lifecycle wrappers often return success when no callback exists. Callers must know which absence is acceptable.
- The rollback marks are single pointers, not lists. The file comments note that list-based tracking may be needed if multiple substreams must be tracked simultaneously for one DAI phase.
- `snd_soc_xlate_tdm_slot_mask()` uses `(1 << slots) - 1`; excessive `slots` values could overflow an unsigned int mask unless constrained by callers/drivers.
- Trigger stop paths keep the last error while continuing to unwind all DAIs, so earlier errors can be overwritten.
- `snd_soc_dai_stream_valid()` treats nonzero `channels_min` as support; invalid or incomplete DAI stream descriptors can silently skip operations.
- Capture mute is skipped when `no_capture_mute` is set, which is correct for hardware but can surprise generic mute callers.

## Test and Build Signals

Build signals are exported GPL symbols for most configuration, activity, and compressed-audio wrappers. Runtime diagnostics flow through `snd_soc_ret()` with DAI name/function context. Useful tests should cover missing optional callbacks, DAI format auto-selection arrays, TDM mask defaults and driver translation, ordered probe/remove, rollback after a failed startup/hw_params/trigger in a multi-DAI runtime, trigger-controlled mute behavior, stream-valid filtering, active-count balancing, and compressed stream startup/shutdown rollback.
