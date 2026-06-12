# Research: sources/linux/include/dt-bindings/clock/sun50i-a64-ccu.h

## Purpose
Defines A64 CCU IDs for PLLs, CPUX, bus gates, MMC/USB/DRAM/display/DSI/HDMI/audio/video/MBUS/GPU clocks. In this repository snapshot it is a public devicetree binding header: it gives stable integer tokens that device tree sources and clock-provider drivers can share without embedding raw numbers. The file is declarative and contains no executable implementation.

## Important APIs/data structures
The exported API is the macro namespace, not C functions or structs. This file has 140 lines and 90 parsed public `#define` constants. Plain numeric IDs span `CLK_PLL_VIDEO0` = `7` through `CLK_GPU` = `114`. The dominant macro groups are `CLK_BUS` (45), `CLK_USB` (6), `CLK_DRAM` (5), `CLK_PLL` (4), `CLK_CSI` (3), `CLK_AC` (2), `CLK_HDMI` (2), `CLK_CPUX` (1).

Representative constants: `CLK_PLL_VIDEO0` = `7`; `CLK_PLL_VIDEO0_2X` = `8`; `CLK_PLL_PERIPH0` = `11`; `CLK_PLL_MIPI` = `17`; `CLK_CPUX` = `21`; `CLK_HDMI` = `110`; `CLK_HDMI_DDC` = `111`; `CLK_MBUS` = `112`; `CLK_DSI_DPHY` = `113`; `CLK_GPU` = `114`. These constants form a flat ID table; any `*_NUM`, `*_MAX`, or `*_END` macros are boundary markers for provider array sizing or validation rather than clocks consumed directly.

## Control flow
There is no runtime control flow. The preprocessor flow is limited to the include guard (`#ifndef _DT_BINDINGS_CLK_SUN50I_A64_H_`, `#define _DT_BINDINGS_CLK_SUN50I_A64_H_`), optional includes, and a sequence of macro definitions. Consumers select a clock by placing the numeric macro in a `clocks` specifier or by using the same ID in a provider table; behavior is implemented outside this header.

## Dependencies
No source-level `#include` dependencies are present in this header. The leading metadata is `No SPDX line found in the leading lines.`. Because this report is scoped to the listed files only, downstream DTS and driver users are described as integration expectations rather than researched call sites.

## Integration points
The integration surface is the devicetree clock binding ABI for Allwinner CCU/R-CCU/display/audio/USB clock specifier IDs. The exact numeric values are externally visible: changing an existing value would desynchronize compiled device trees, dt-binding examples, and provider-side clock arrays. New constants should be appended or placed only where the hardware binding and provider implementation both expect the resulting index.

## Risks
The main risk is ID drift: reordering, renumbering, or deleting constants can silently bind a consumer to the wrong parent, gate, PLL, reset, or peripheral clock. Gaps in numbering may be intentional hardware/register alignment or compatibility padding, so automatic compaction would be unsafe. Alias and boundary macros require extra care because they may be used to size arrays or preserve deprecated names. Include-extending files also risk duplicate IDs if additions overlap the imported base namespace.

## Test/build signals
Useful validation signals are C preprocessing of this header, dt-binding schema checks that reference the clock provider, and kernel builds that include the corresponding clock driver. For this source-only review, the local signals are: the file exists at the requested path, has a single-inclusion guard, parses as a list of public macros, and has the expected source-level include relationships described above.
