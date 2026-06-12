# Research: sources/linux/drivers/memory/tegra/mc.h

## Purpose
This local header defines Tegra memory-controller register offsets, interrupt/error bit masks, MMIO helper functions, SoC data externs, common reset operations, IRQ helper declarations, and internal interconnect node IDs.

## Important APIs and Data Structures
Important register constants include `MC_INTSTATUS`, `MC_INTMASK`, EMEM arbitration/timing registers, `MC_TIMING_CONTROL`, `MC_GLOBAL_INTSTATUS`, error-status bitfields, and many Tegra264 MSS HUB/MCF/SBS interrupt registers. `MC_BROADCAST_CHANNEL` is the sentinel channel value for broadcast channel MMIO.

Inline helpers include `tegra_mc_scale_percents()`, `icc_provider_to_tegra_mc()`, `mc_ch_readl()`, `mc_ch_writel()`, `mc_readl()`, and `mc_writel()`. External declarations expose `tegra_mc_reset_ops_common`, SoC descriptors such as `tegra114_mc_soc`, Tegra30/186 ops, `tegra30_mc_handle_irq()`, status/error name arrays, and internal ICC IDs `TEGRA_ICC_MC`, `TEGRA_ICC_EMC`, and `TEGRA_ICC_EMEM`.

## Control Flow
There is no standalone runtime flow, but the inline MMIO helpers define how `mc.c` and SoC files access legacy, channelized, and broadcast register spaces. If no broadcast-channel registers are mapped, channel reads return zero and channel writes are ignored.

## Dependencies
The header depends on Linux bits, I/O, and types headers plus public `<soc/tegra/mc.h>` for core Tegra MC structures. Conditional externs depend on architecture config symbols, matching the Makefile's per-SoC object inclusion.

## Integration Points
`mc.c` uses this header for register offsets, interrupt decoding, reset ops, ICC conversion, and MMIO helpers. SoC data files such as `tegra114.c` use it to publish `struct tegra_mc_soc` objects. EMC drivers use some declarations indirectly through `mc.c` APIs and public Tegra MC structures.

## Risks
The header mixes register definitions for multiple generations, so users must select offsets matching the SoC data path. Conditional extern declarations must stay aligned with Makefile object inclusion or link failures occur. Channel helpers silently no-op when broadcast registers are unavailable, which is correct for non-channelized hardware but dangerous if a channelized SoC failed to map those resources.

## Test and Build Signals
Compile coverage should include legacy and channelized Tegra configs to validate conditional declarations. Runtime validation is indirect through MC interrupt handling, timing writes, reset operations, and ICC setup using the constants and helpers defined here.
