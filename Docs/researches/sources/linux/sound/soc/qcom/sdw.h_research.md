# Research: sources/linux/sound/soc/qcom/sdw.h

## Purpose

`sdw.h` declares Qualcomm shared SoundWire lifecycle helpers for ASoC machine drivers.

## Important APIs/Data Structures

- `qcom_snd_sdw_startup()` allocates and assigns SoundWire stream runtime state.
- `qcom_snd_sdw_shutdown()` releases a stream.
- `qcom_snd_sdw_prepare()` prepares/enables a stream using a caller-owned `stream_prepared` flag.
- `qcom_snd_sdw_get_stream()` retrieves the current stream runtime.
- `qcom_snd_sdw_hw_free()` disables and deprepares a prepared stream.

## Control Flow

The header has no executable logic. It defines the machine-driver contract implemented in `sdw.c` and used in `snd_soc_ops` callbacks.

## Dependencies

It depends on `struct snd_pcm_substream` from ASoC/PCM headers and `struct sdw_stream_runtime` from Linux SoundWire headers.

## Integration Points

Machine drivers include this header to reuse common SoundWire stream handling instead of duplicating per-card lifecycle logic.

## Risks

Callers must pass a valid prepared-state boolean with lifetime at least as long as the PCM stream. Misordered use of startup, prepare, hw_free, and shutdown can leak or double-release SoundWire stream state.

## Test/Build Signals

Compile-time signals are successful inclusion by Qualcomm machine drivers. Runtime signals are balanced SoundWire stream transitions on supported DAI IDs.
