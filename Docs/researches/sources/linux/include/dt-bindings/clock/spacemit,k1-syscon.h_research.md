# Research: sources/linux/include/dt-bindings/clock/spacemit,k1-syscon.h

## Purpose
Defines K1 syscon clock IDs and reset IDs across PLL, peripheral, APBC, APMU, ISP, VPU, CCIC, GPU, and always-on domains. In this repository snapshot it is a public devicetree binding header: it gives stable integer tokens that device tree sources and clock-provider drivers can share without embedding raw numbers. The file is declarative and contains no executable implementation.

## Important APIs/data structures
The exported API is the macro namespace, not C functions or structs. This file has 394 lines and 365 parsed public `#define` constants. Plain numeric IDs span `CLK_CCI550` = `0` through `CLK_SSPA1_I2S_BCLK` = `101`. The dominant macro groups are `CLK_PLL1` (38), `CLK_PLL3` (12), `RESET_RCPU2` (10), `CLK_PLL2` (9), `CLK_DPU` (9), `CLK_CPU` (7), `RESET_RCPU` (7), `RESET_APBC2` (7).

Representative constants: `CLK_PLL1` = `0`; `CLK_PLL2` = `1`; `CLK_PLL3` = `2`; `CLK_PLL1_D2` = `3`; `CLK_PLL1_D3` = `4`; `RESET_APBC2_TWSI3` = `2`; `RESET_APBC2_RTC` = `3`; `RESET_APBC2_TIMERS0` = `4`; `RESET_APBC2_KPC` = `5`; `RESET_APBC2_GPIO` = `6`. These constants form a flat ID table; any `*_NUM`, `*_MAX`, or `*_END` macros are boundary markers for provider array sizing or validation rather than clocks consumed directly.

## Control flow
There is no runtime control flow. The preprocessor flow is limited to the include guard (`#ifndef _DT_BINDINGS_SPACEMIT_CCU_H_`, `#define _DT_BINDINGS_SPACEMIT_CCU_H_`), optional includes, and a sequence of macro definitions. Consumers select a clock by placing the numeric macro in a `clocks` specifier or by using the same ID in a provider table; behavior is implemented outside this header.

## Dependencies
No source-level `#include` dependencies are present in this header. The leading metadata is `SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause)`. Because this report is scoped to the listed files only, downstream DTS and driver users are described as integration expectations rather than researched call sites.

## Integration points
The integration surface is the devicetree clock binding ABI for Spacemit K-series syscon/APMU/PMU clock domains and reset lines. The exact numeric values are externally visible: changing an existing value would desynchronize compiled device trees, dt-binding examples, and provider-side clock arrays. New constants should be appended or placed only where the hardware binding and provider implementation both expect the resulting index.

## Risks
The main risk is ID drift: reordering, renumbering, or deleting constants can silently bind a consumer to the wrong parent, gate, PLL, reset, or peripheral clock. Gaps in numbering may be intentional hardware/register alignment or compatibility padding, so automatic compaction would be unsafe. Alias and boundary macros require extra care because they may be used to size arrays or preserve deprecated names. Include-extending files also risk duplicate IDs if additions overlap the imported base namespace.

## Test/build signals
Useful validation signals are C preprocessing of this header, dt-binding schema checks that reference the clock provider, and kernel builds that include the corresponding clock driver. For this source-only review, the local signals are: the file exists at the requested path, has a single-inclusion guard, parses as a list of public macros, and has the expected source-level include relationships described above.
