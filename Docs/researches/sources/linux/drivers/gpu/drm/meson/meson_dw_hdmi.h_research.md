# Research: sources/linux/drivers/gpu/drm/meson/meson_dw_hdmi.h

## Purpose

This header defines Meson HDMI TOP block register offsets and interrupt bit masks used by `meson_dw_hdmi.c`. It documents reset, clock, HPD filtering, interrupt, BIST, TMDS clock-pattern, revocation-memory status, and HPD/RxSense status registers.

## Important APIs/Data Structures

There are no functions or C data structures. The important API surface is the macro set:

- `HDMITX_TOP_SW_RESET`, `HDMITX_TOP_CLK_CNTL`, and `HDMITX_TOP_BIST_CNTL` control reset, clock gates, and normal/diagnostic TMDS output.
- `HDMITX_TOP_HPD_FILTER`, `HDMITX_TOP_INTR_MASKN`, `HDMITX_TOP_INTR_STAT`, and `HDMITX_TOP_INTR_STAT_CLR` support HPD/RxSense/core interrupt handling.
- `HDMITX_TOP_INTR_CORE`, `HDMITX_TOP_INTR_HPD_RISE`, `HDMITX_TOP_INTR_HPD_FALL`, `HDMITX_TOP_INTR_RXSENSE_RISE`, and `HDMITX_TOP_INTR_RXSENSE_FALL` name interrupt bits.
- `HDMITX_TOP_TMDS_CLK_PTTN_01`, `HDMITX_TOP_TMDS_CLK_PTTN_23`, and `HDMITX_TOP_TMDS_CLK_PTTN_CNTL` are used for TMDS clock pattern loading.
- `HDMITX_TOP_STAT0` exposes filtered HPD/RxSense status.

## Control Flow

The header is passive, but its definitions shape the HDMI driver's control flow. Initialization releases TOP reset, enables TOP clocks, selects normal PHY output, clears and unmasks core interrupts, and sets HPD filters. PHY init programs TMDS clock pattern registers before resetting the PHY. The IRQ handler reads `HDMITX_TOP_INTR_STAT`, clears via `HDMITX_TOP_INTR_STAT_CLR`, and branches on HPD rise/fall bits.

## Dependencies

The macros assume Linux `BIT()` is available through the including C file. Register addresses are logical TOP register numbers; pre-G12A access writes them through the indexed TOP channel, while G12A access shifts them into direct MMIO offsets in `meson_dw_hdmi.c`.

## Integration Points

This header is tightly paired with `meson_dw_hdmi.c` and the HDMI TOP hardware block. It also indirectly coordinates with `meson_encoder_hdmi.c`, because HPD and TMDS setup determine whether the bridge chain sees a connected HDMI sink and can drive the selected mode.

## Risks

Many comments describe bit fields that are SoC-version dependent. Misusing G12A-only bits on older indexed TOP access or omitting new interrupt bits on newer hardware could cause lost HPD/RxSense events. The register comments use hardware reset semantics where some bits are active-high reset lines; callers must preserve the intended polarity.

## Test/Build Signals

Compile-time validation is limited to macro use by `meson_dw_hdmi.c`. Runtime signals include successful TOP reset release, reliable HPD filtering, interrupt clearing without storms, and correct TMDS pattern load for both normal and high TMDS clock modes.
