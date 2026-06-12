# Research: sources/linux/sound/soc/tegra/tegra_isomgr_bw.c

## Purpose
This file implements ADMA interconnect bandwidth accounting for Tegra audio DMA interfaces. It estimates per-PCM-device bandwidth from runtime PCM parameters and requests aggregate bandwidth on an interconnect path.

## Important APIs/data structures
The exported functions are `tegra_isomgr_adma_register()`, `tegra_isomgr_adma_unregister()`, and `tegra_isomgr_adma_setbw()`. Runtime state is `struct tegra_adma_isomgr`, reached through `struct tegra_admaif`. It holds an ICC path, per-stream/per-device bandwidth arrays, current aggregate bandwidth, maximum PCM device count, maximum bandwidth, and a mutex.

## Control flow
Registration allocates `tegra_adma_isomgr`, gets the `write` interconnect path, derives `max_pcm_device` from ADMAIF SoC channel count, computes a conservative maximum from stream count, maximum sample rate, bytes per sample, maximum stream channels, and device count, allocates one bandwidth array per stream direction, initializes the mutex, and attaches state to ADMAIF. `setbw()` validates ADMAIF state, PCM runtime, and device index; it skips redundant set/reset calls; for running streams it calculates KB/s as channels times rate in kHz times sample bytes; then it updates aggregate bandwidth under the mutex, stores the per-device amount, and calls `icc_set_bw()`.

## Dependencies
The file depends on the Linux interconnect framework, ALSA PCM runtime helpers, ASoC DAI driver data, and ADMAIF internals from `tegra210_admaif.h`.

## Integration points
ADMAIF DAI trigger or stream lifecycle code can call `tegra_isomgr_adma_setbw()` when streams start and stop. Device tree must expose an interconnect path named `write` for active bandwidth management.

## Risks
The calculation divides `runtime->rate` by 1000, so low or non-kHz-aligned rates are rounded down. Bandwidth saturation clamps additional streams to remaining max bandwidth. `icc_set_bw()` is called after releasing the mutex, while `current_bandwidth` is shared state. Missing ICC config silently disables accounting by leaving ADMAIF without `adma_isomgr`.

## Test/build signals
Build requires interconnect and ADMAIF definitions. Runtime signals include ICC acquisition failures, invalid PCM device errors, negative format-width errors, debug logs showing requested bandwidth, and `icc_set_bw()` return values. Tests should start and stop concurrent playback/capture devices and verify aggregate bandwidth returns to zero.
