# Research: sources/linux/include/dt-bindings/clock/sun5i-ccu.h

## Purpose
Defines sun5i CCU IDs for CPU/AHB/APB gates, MMC/SPI/I2S/USB/display/video/audio/HDMI/GPU/MBUS/IEP clocks. In this repository snapshot it is a public devicetree binding header: it gives stable integer tokens that device tree sources and clock-provider drivers can share without embedding raw numbers. The file is declarative and contains no executable implementation.

## Important APIs/data structures
The exported API is the macro namespace, not C functions or structs. This file has 97 lines and 81 parsed public `#define` constants. Plain numeric IDs span `CLK_HOSC` = `1` through `CLK_IEP` = `100`. The dominant macro groups are `CLK_AHB` (27), `CLK_DRAM` (8), `CLK_APB1` (7), `CLK_APB0` (6), `CLK_USB` (3), `CLK_PLL` (2), `CLK_DE` (2), `CLK_TCON` (2).

Representative constants: `CLK_HOSC` = `1`; `CLK_PLL_VIDEO0_2X` = `9`; `CLK_PLL_VIDEO1_2X` = `16`; `CLK_CPU` = `17`; `CLK_AHB_OTG` = `23`; `CLK_AVS` = `96`; `CLK_HDMI` = `97`; `CLK_GPU` = `98`; `CLK_MBUS` = `99`; `CLK_IEP` = `100`. These constants form a flat ID table; any `*_NUM`, `*_MAX`, or `*_END` macros are boundary markers for provider array sizing or validation rather than clocks consumed directly.

## Control flow
There is no runtime control flow. The preprocessor flow is limited to the include guard (`#ifndef _DT_BINDINGS_CLK_SUN5I_H_`, `#define _DT_BINDINGS_CLK_SUN5I_H_`), optional includes, and a sequence of macro definitions. Consumers select a clock by placing the numeric macro in a `clocks` specifier or by using the same ID in a provider table; behavior is implemented outside this header.

## Dependencies
No source-level `#include` dependencies are present in this header. The leading metadata is `SPDX-License-Identifier: GPL-2.0-or-later`. Because this report is scoped to the listed files only, downstream DTS and driver users are described as integration expectations rather than researched call sites.

## Integration points
The integration surface is the devicetree clock binding ABI for Allwinner CCU/R-CCU/display/audio/USB clock specifier IDs. The exact numeric values are externally visible: changing an existing value would desynchronize compiled device trees, dt-binding examples, and provider-side clock arrays. New constants should be appended or placed only where the hardware binding and provider implementation both expect the resulting index.

## Risks
The main risk is ID drift: reordering, renumbering, or deleting constants can silently bind a consumer to the wrong parent, gate, PLL, reset, or peripheral clock. Gaps in numbering may be intentional hardware/register alignment or compatibility padding, so automatic compaction would be unsafe. Alias and boundary macros require extra care because they may be used to size arrays or preserve deprecated names. Include-extending files also risk duplicate IDs if additions overlap the imported base namespace.

## Test/build signals
Useful validation signals are C preprocessing of this header, dt-binding schema checks that reference the clock provider, and kernel builds that include the corresponding clock driver. For this source-only review, the local signals are: the file exists at the requested path, has a single-inclusion guard, parses as a list of public macros, and has the expected source-level include relationships described above.
