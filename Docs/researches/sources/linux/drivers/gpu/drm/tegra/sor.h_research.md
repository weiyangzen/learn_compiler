# Research: sources/linux/drivers/gpu/drm/tegra/sor.h

## Purpose
This header defines the Tegra SOR register map and bitfield macros used by the SOR display-output driver. It covers core SOR state, power, PLL, lane sequencing, DP link/training, HDMI infoframes/audio, HDA scratch interrupts, and HDMI 2.0 scrambling controls.

## Important APIs/Data Structures
- The file is macro-only; it exports register offsets such as `SOR_STATE1`, `SOR_CLK_CNTRL`, `SOR_DP_LINKCTL0`, `SOR_HDMI_CTRL`, `SOR_AUDIO_CNTRL`, and `SOR_INT_STATUS`.
- Bitfield helpers such as `SOR_STATE_ASY_OWNER(x)`, `SOR_CLK_CNTRL_DP_LINK_SPEED(x)`, `SOR_DP_LINKCTL_LANE_COUNT(x)`, `SOR_DP_CONFIG_WATERMARK(x)`, and `SOR_XBAR_CTRL_LINK0_XSEL()` encode values for register writes.
- Lane-control macros describe per-lane powerdown, common-mode precharge, drive current, pre-emphasis, post-cursor, and TX pull-up fields.
- HDMI and audio macros define infoframe headers, ACR/N values, HDA ELD writes, HDA presence bits, and scratch interrupt/status fields.

## Control Flow
The header has no runtime control flow. Its macros are consumed by `sor.c` while sequencing SOR power, PLL setup, DP link training, HDMI infoframes, audio setup, and debugfs register dumps. The numeric offsets are sometimes wrapped by per-SoC register tables in `sor.c` because later Tegra SoCs relocate groups of SOR registers.

## Dependencies
The header depends only on C preprocessor inclusion and the surrounding driver using 32-bit MMIO register access. It is included by `sor.c`, which supplies the typed device state, tracing, and read/write helpers.

## Integration Points
Every SOR MMIO access in `sor.c` ultimately uses these offsets and bit definitions. Debugfs register listings in `sor.c` mirror many of these names, while DP, HDMI, and audio helper paths combine multiple macros to build hardware command words.

## Risks
Incorrect bit shifts or offset values directly affect display hardware programming and can cause blank displays, unstable links, or broken audio. Some register groups have SoC-specific relocated offsets, so using fixed offsets where `sor.c` expects `soc->regs` indirection would be unsafe. Several fields encode hardware semantics with sparse values, so callers must mask before ORing new values to avoid preserving stale state.

## Test/Build Signals
Build signals are compile-time: all macros must remain visible to `sor.c` and must not conflict with Linux headers. Runtime signals include successful HDMI/DP bring-up, correct debugfs register reads, stable DP training patterns, valid HDMI infoframes, and HDA audio detection via scratch interrupts.
