# Research: sources/linux/sound/soc/qcom/sdw.c

## Purpose

`sdw.c` provides shared Qualcomm ASoC SoundWire helper functions for machine drivers. It identifies SoundWire-capable CPU DAI IDs, allocates/releases SoundWire stream runtimes, propagates codec channel maps where needed, and prepares/enables or disables/deprepares streams.

## Important APIs/Data Structures

- `qcom_snd_is_sdw_dai()` classifies Q6AFE codec DMA, SLIMbus, and selected LPASS CDC DMA IDs as SoundWire paths.
- `qcom_snd_sdw_startup()` allocates an `sdw_stream_runtime` and attaches it to codec DAIs.
- `qcom_snd_sdw_prepare()` prepares and enables a stream once per caller-provided boolean.
- `qcom_snd_sdw_get_stream()` retrieves the codec-side stream runtime.
- `qcom_snd_sdw_shutdown()` and `qcom_snd_sdw_hw_free()` release and disable streams.

## Control Flow

Startup returns immediately for non-SoundWire IDs. For SoundWire IDs it allocates a stream, sets it on each codec DAI, and optionally mirrors channel maps for special CPU IDs. Prepare locates the stream, skips already prepared streams, prepares it, enables it, and records prepared state. Hw-free disables and deprepares only if the flag is set. Shutdown releases the stream.

## Dependencies

The file depends on Linux SoundWire core APIs, ASoC DAI stream APIs, Qualcomm Q6AFE and LPASS binding IDs, and caller-owned per-DAI prepared flags.

## Integration Points

SC7280, SDM845, SM8250, SC8280XP, X1E80100, and similar machine drivers call these helpers from `snd_soc_ops`.

## Risks

Correctness depends on CPU DAI IDs being classified accurately. The caller must provide stable prepared-state storage indexed consistently with DAI IDs. `qcom_snd_sdw_shutdown()` calls `sdw_release_stream()` even if no stream is found, relying on SoundWire API tolerance.

## Test/Build Signals

Runtime signals include successful SoundWire stream allocation at startup, PA/click-pop safe prepare-before-codec-enable ordering, and balanced disable/deprepare/release during hw_free and shutdown.
