# Research: sources/linux/include/dt-bindings/clock/sun7i-a20-ccu.h

## Purpose
Adds A20-specific CCU IDs on top of the A10 binding for MBUS, HDMI1, and output clocks. In this repository snapshot it is a public devicetree binding header: it gives stable integer tokens that device tree sources and clock-provider drivers can share without embedding raw numbers. The file is declarative and contains no executable implementation.

## Important APIs/data structures
The exported API is the macro namespace, not C functions or structs. This file has 53 lines and 5 parsed public `#define` constants. Plain numeric IDs span `CLK_MBUS` = `166` through `CLK_OUT_B` = `170`. The dominant macro groups are `CLK_HDMI1` (2), `CLK_OUT` (2), `CLK_MBUS` (1).

Representative constants: `CLK_MBUS` = `166`; `CLK_HDMI1_SLOW` = `167`; `CLK_HDMI1` = `168`; `CLK_OUT_A` = `169`; `CLK_OUT_B` = `170`. These constants form a flat ID table; any `*_NUM`, `*_MAX`, or `*_END` macros are boundary markers for provider array sizing or validation rather than clocks consumed directly.

## Control flow
There is no runtime control flow. The preprocessor flow is limited to the include guard (`#ifndef _DT_BINDINGS_CLK_SUN7I_A20_H_`, `#define _DT_BINDINGS_CLK_SUN7I_A20_H_`), optional includes, and a sequence of macro definitions. Consumers select a clock by placing the numeric macro in a `clocks` specifier or by using the same ID in a provider table; behavior is implemented outside this header.

## Dependencies
Source-level includes: `#include <dt-bindings/clock/sun4i-a10-ccu.h>`. The local file only adds A20-specific IDs after importing the A10 base set. The leading metadata is `No SPDX line found in the leading lines.`. Because this report is scoped to the listed files only, downstream DTS and driver users are described as integration expectations rather than researched call sites.

## Integration points
The integration surface is the devicetree clock binding ABI for Allwinner CCU/R-CCU/display/audio/USB clock specifier IDs. The exact numeric values are externally visible: changing an existing value would desynchronize compiled device trees, dt-binding examples, and provider-side clock arrays. New constants should be appended or placed only where the hardware binding and provider implementation both expect the resulting index.

## Risks
The main risk is ID drift: reordering, renumbering, or deleting constants can silently bind a consumer to the wrong parent, gate, PLL, reset, or peripheral clock. Gaps in numbering may be intentional hardware/register alignment or compatibility padding, so automatic compaction would be unsafe. Alias and boundary macros require extra care because they may be used to size arrays or preserve deprecated names. Include-extending files also risk duplicate IDs if additions overlap the imported base namespace.

## Test/build signals
Useful validation signals are C preprocessing of this header, dt-binding schema checks that reference the clock provider, and kernel builds that include the corresponding clock driver. For this source-only review, the local signals are: the file exists at the requested path, has a single-inclusion guard, parses as a list of public macros, and has the expected source-level include relationships described above.
