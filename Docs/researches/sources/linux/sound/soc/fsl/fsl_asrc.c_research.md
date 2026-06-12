# Research: sources/linux/sound/soc/fsl/fsl_asrc.c

## Purpose

This file implements the Freescale/NXP ASRC ASoC DAI driver and the core hardware control routines shared with the ASRC PCM DMA and memory-to-memory conversion paths. It owns register initialization, pair allocation, sample-rate conversion configuration, clock selection, runtime PM, IRQ error accounting, and SoC-specific clock-map/data selection.

## Important APIs and Data Structures

- `supported_asrc_rate` and `fsl_asrc_rate_constraints` define the valid ASRC sample-rate set.
- Clock maps translate public `enum asrc_inclk` and `enum asrc_outclk` values into ASRCSR register encodings for i.MX35, i.MX53, i.MX8QM, i.MX8QXP, and i.MX952.
- `fsl_asrc_request_pair()` and `fsl_asrc_release_pair()` reserve/free ASRC pairs and channel counts under `asrc->lock`.
- `fsl_asrc_config_pair()` validates channels, sample formats, rates, ratio limits, clock divisors, word widths, watermarks, and ideal-ratio processing.
- `fsl_asrc_start_pair()` and `fsl_asrc_stop_pair()` enable/disable a pair and manage initialization wait and overload interrupts.
- DAI callbacks `fsl_asrc_dai_startup()`, `fsl_asrc_dai_hw_params()`, `fsl_asrc_dai_hw_free()`, and `fsl_asrc_dai_trigger()` connect ALSA PCM lifecycle to ASRC pair operations.
- M2M hooks such as `fsl_asrc_m2m_prepare()`, `fsl_asrc_m2m_start()`, `fsl_asrc_m2m_calc_out_len()`, and `fsl_asrc_m2m_get_cap()` populate function pointers in `struct fsl_asrc`.
- `fsl_asrc_runtime_resume()` and `fsl_asrc_runtime_suspend()` manage clocks and regcache state.

## Control Flow

Probe allocates `struct fsl_asrc` and private SoC state, maps registers, creates a regmap, requests the IRQ, obtains `mem`, `ipg`, optional `spba`, and all `asrck_x` clocks, installs function pointers, selects the clock map from compatible data, reads ASRC output rate/format properties, enables runtime PM, initializes hardware registers, registers the ASoC DAI/component, and initializes the M2M compressed device.

For PCM DAI use, startup applies channel/rate constraints. `hw_params` requests a pair for the stream channel count, builds an `asrc_config` using either user parameters or ASRC back-end defaults depending on stream direction, chooses internal clocks or ideal-ratio mode, and configures the hardware. Trigger starts or stops the selected pair. `hw_free` releases the pair.

For M2M use, the function pointers configured in probe are called by `fsl_asrc_m2m.c`: prepare configures ideal-ratio conversion, start adjusts watermarks, stop disables the pair, and resume re-primes input FIFO state.

## Dependencies

The driver depends on Linux regmap, clk, DMA mapping, runtime PM, device-tree match data, ALSA ASoC DAI/component APIs, DMAengine PCM definitions, and the shared ASRC structs in `fsl_asrc.h` and `fsl_asrc_common.h`. The M2M entry points declared in the common header are linked from `fsl_asrc_m2m.c`, while the component driver exported from `fsl_asrc_dma.c` supplies PCM platform operations.

## Integration Points

- Machine-card ASRC DPCM links point to this platform and use `ASRC-Playback`/`ASRC-Capture` stream names.
- `fsl_asrc_component` from `fsl_asrc_dma.c` is registered here as the component implementation for PCM DMA.
- The M2M compressed sound card is initialized and torn down by `fsl_asrc_m2m_init()` and `fsl_asrc_m2m_exit()`.
- Device-tree compatibles in `fsl_asrc_ids` select `fsl_asrc_soc_data` flags: EDMA use, channel-count field width, and start-before-DMA behavior.
- DMA channel names use `rxa`, `txa`, `rxb`, `txb`, and so on, derived from pair index and direction.

## Risks

- `fsl_asrc_dai_hw_params()` stores a stack `struct asrc_config` pointer in `pair_priv->config`; the pointer is consumed during the same call, but it must not be retained for later use.
- The pair allocation order A, C, B is intentional because B channel placement depends on A; changing it can break channel assignment.
- Clock-map indexes and `asrck_x` clock rates directly determine whether internal ratio mode is possible. Missing exact divisors silently falls back to ideal-ratio mode in clock selection.
- Ideal-ratio output length subtracts `ASRC_OUTPUT_LAST_SAMPLE`; very small buffers can underflow if not validated by callers.
- Runtime resume restores regcache and then restarts previously enabled pairs. Changes to register volatility or cache-only behavior can disturb active streams.
- IRQ handling records errors on all active pairs when status bits match; consumers must inspect `pair->error` if they need per-conversion diagnostics.

## Test and Build Signals

- Build should include this file with `fsl_asrc_dma.c` and `fsl_asrc_m2m.c`; missing either exported symbol set will fail linking.
- DT tests should cover all compatibles, especially i.MX8 clock-map property validation and legacy `fsl,asrc-width` fallback.
- Runtime tests should include PCM playback and capture through ASRC, M2M conversion, suspend/resume with active pair state, unsupported format/rate rejection, and EDMA versus SDMA SoC variants.
- Useful logs include pair allocation failures, unsupported sample rate/format errors, initialization timeout warnings, and ASRC overload debug messages.
