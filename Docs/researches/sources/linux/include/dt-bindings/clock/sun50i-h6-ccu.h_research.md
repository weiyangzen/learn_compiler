# Research: sources/linux/include/dt-bindings/clock/sun50i-h6-ccu.h

## Purpose
Defines H6 CCU IDs for PLL-derived CPU/APB clocks, display/GPU/video/audio, DMA/MMC/UART/I2C/SPI, USB, TCON, CSI, and HDCP. In this repository snapshot it is a public devicetree binding header: it gives stable integer tokens that device tree sources and clock-provider drivers can share without embedding raw numbers. The file is declarative and contains no executable implementation.

## Important APIs/data structures
The exported API is the macro namespace, not C functions or structs. This file has 125 lines and 110 parsed public `#define` constants. Plain numeric IDs span `CLK_PLL_PERIPH0` = `3` through `CLK_BUS_HDCP` = `137`. The dominant macro groups are `CLK_BUS` (55), `CLK_MBUS` (7), `CLK_USB` (7), `CLK_PCIE` (5), `CLK_HDMI` (3), `CLK_CSI` (3), `CLK_TCON` (2), `CLK_PLL` (1).

Representative constants: `CLK_PLL_PERIPH0` = `3`; `CLK_CPUX` = `21`; `CLK_APB1` = `26`; `CLK_DE` = `29`; `CLK_BUS_DE` = `30`; `CLK_CSI_TOP` = `133`; `CLK_CSI_MCLK` = `134`; `CLK_BUS_CSI` = `135`; `CLK_HDCP` = `136`; `CLK_BUS_HDCP` = `137`. These constants form a flat ID table; any `*_NUM`, `*_MAX`, or `*_END` macros are boundary markers for provider array sizing or validation rather than clocks consumed directly.

## Control flow
There is no runtime control flow. The preprocessor flow is limited to the include guard (`#ifndef _DT_BINDINGS_CLK_SUN50I_H6_H_`, `#define _DT_BINDINGS_CLK_SUN50I_H6_H_`), optional includes, and a sequence of macro definitions. Consumers select a clock by placing the numeric macro in a `clocks` specifier or by using the same ID in a provider table; behavior is implemented outside this header.

## Dependencies
No source-level `#include` dependencies are present in this header. The leading metadata is `SPDX-License-Identifier: (GPL-2.0+ OR MIT)`. Because this report is scoped to the listed files only, downstream DTS and driver users are described as integration expectations rather than researched call sites.

## Integration points
The integration surface is the devicetree clock binding ABI for Allwinner CCU/R-CCU/display/audio/USB clock specifier IDs. The exact numeric values are externally visible: changing an existing value would desynchronize compiled device trees, dt-binding examples, and provider-side clock arrays. New constants should be appended or placed only where the hardware binding and provider implementation both expect the resulting index.

## Risks
The main risk is ID drift: reordering, renumbering, or deleting constants can silently bind a consumer to the wrong parent, gate, PLL, reset, or peripheral clock. Gaps in numbering may be intentional hardware/register alignment or compatibility padding, so automatic compaction would be unsafe. Alias and boundary macros require extra care because they may be used to size arrays or preserve deprecated names. Include-extending files also risk duplicate IDs if additions overlap the imported base namespace.

## Test/build signals
Useful validation signals are C preprocessing of this header, dt-binding schema checks that reference the clock provider, and kernel builds that include the corresponding clock driver. For this source-only review, the local signals are: the file exists at the requested path, has a single-inclusion guard, parses as a list of public macros, and has the expected source-level include relationships described above.
