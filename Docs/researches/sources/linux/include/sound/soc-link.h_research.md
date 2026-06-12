# Research: sources/linux/include/sound/soc-link.h

## Purpose
This header declares ASoC DAI-link operation helpers that wrap machine link callbacks for PCM and compressed streams.

## Important APIs and Data Structures
The public APIs include link init/exit, backend hardware-parameter fixup, PCM startup/shutdown/prepare/hw_params/hw_free/trigger, and compressed startup/shutdown/set_params helpers. They operate on `struct snd_soc_pcm_runtime`, `struct snd_pcm_substream`, `struct snd_pcm_hw_params`, and `struct snd_compr_stream`.

## Control Flow
When a runtime is created, `snd_soc_link_init()` prepares link-level state and `snd_soc_link_exit()` tears it down. During PCM lifecycle, the ASoC core calls the link helper for each stream stage, optionally passing rollback flags for shutdown, hw_free, and trigger unwinding. Backend links can rewrite hardware params through `snd_soc_link_be_hw_params_fixup()`. Compressed streams use the parallel compressed-link helpers.

## Dependencies
The header depends on ASoC PCM runtimes, DAI link callbacks in `struct snd_soc_dai_link`, PCM parameter types, and compressed audio stream types. It is part of the ASoC core split included by implementation code.

## Integration Points
It sits between generic ASoC PCM/compress core code and machine-driver `snd_soc_dai_link` callbacks declared in `soc.h`. It complements component and DAI dispatch helpers by covering the link-level operation layer.

## Risks
Rollback-aware helpers must match the core’s partial-operation sequencing or machine callbacks can be run twice or skipped. BE parameter fixup must preserve constraints required by both frontend and backend. Compressed and PCM link paths have separate callback sets and must not be mixed.

## Test and Build Signals
Build signals include ASoC core and machine drivers compiling. Runtime signals include link init/exit around runtime creation/removal, expected machine callback order during stream startup and shutdown, correct BE hw_params fixup, and clean rollback after failures.
