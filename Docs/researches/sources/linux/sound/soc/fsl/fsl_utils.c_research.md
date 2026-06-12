# Research: sources/linux/sound/soc/fsl/fsl_utils.c

## Purpose

This file provides shared Freescale/NXP ASoC utility functions used by machine and CPU DAI drivers. It includes legacy DMA channel discovery, PLL clock lookup/reparenting, clock-derived PCM rate constraints, and runtime-PM-safe wrappers around volatile ALSA mixer control get/put helpers.

## Important APIs/Data Structures

- `fsl_asoc_get_dma_channel` parses a legacy SSI DMA phandle, fills DAI platform name, DMA channel ID, and DMA controller ID.
- `fsl_asoc_get_pll_clocks` obtains optional `pll8k` and `pll11k` clock sources.
- `fsl_asoc_reparent_pll_clocks` walks clock parents and switches the relevant parent to the 8 kHz or 11.025 kHz PLL family based on target ratio.
- `fsl_asoc_constrain_rates` filters a PCM rate constraint list to rates exactly divisible by available PLL or external clocks.
- `fsl_asoc_get_xr_sx`, `fsl_asoc_put_xr_sx`, `fsl_asoc_get_enum_double`, `fsl_asoc_put_enum_double`, `fsl_asoc_get_volsw`, and `fsl_asoc_put_volsw` wrap standard ASoC control helpers with `pm_runtime_resume_and_get` and autosuspend put.

## Control Flow

DMA discovery parses the named phandle from an SSI node, validates `fsl,ssi-dma-channel`, derives the platform device name from the resource address and node name, reads `cell-index` from the channel and parent DMA node, and releases node references. PLL lookup quietly maps missing clocks to `NULL`. Reparenting walks up from a supplied clock until it finds either PLL parent, then switches to `pll8k` when the target ratio is divisible by 8000 and `pll11k` otherwise. Rate constraint filtering copies the original constraint and, when clocks are present, builds a filtered list of rates dividing at least one clock; it falls back to the original list if none match. Mixer wrappers resume the component device before accessing volatile registers and suppress positive "changed" return values for volatile put paths.

## Dependencies

The file depends on Linux clock, clock provider, OF address parsing, module export infrastructure, PM runtime, and ALSA SoC control APIs. It includes `fsl_utils.h` for public prototypes and macro definitions.

## Integration Points

`fsl_sai.c`, `fsl_spdif.c`, and `fsl_xcvr.c` use PLL helpers for rate selection and parent switching. Timestamp and volatile controls in SAI/XCVR use the mixer wrapper functions through macros in `fsl_utils.h`. Legacy Freescale machine drivers can use the DMA discovery helper to connect SSI nodes to DMA platform devices.

## Risks

`fsl_asoc_get_dma_channel` assumes legacy OF properties and writes into a preallocated `dai->platforms->name` buffer of `DAI_NAME_SIZE`. `fsl_asoc_reparent_pll_clocks` mutates the `ratio` argument with `do_div`, so callers must pass a disposable value. Rate filtering calls `clk_get_rate` inside the loop repeatedly and treats a `NULL` clock as rate zero through the common clock API path. The volatile control wrappers return zero for successful changes to avoid notifications, which is intentional but can surprise callers expecting normal ALSA change semantics.

## Test/Build Signals

Build validation should confirm exported symbols resolve for all FSL ASoC users. Runtime validation should cover systems with both PLL clocks, only one or no PLL clocks, external clocks, and volatile mixer controls while the component is runtime suspended. Failure signals include invalid DMA phandles, missing `cell-index`, PLL parent switch warnings, empty filtered rate lists falling back to original constraints, and PM runtime resume errors propagated to control reads/writes.
