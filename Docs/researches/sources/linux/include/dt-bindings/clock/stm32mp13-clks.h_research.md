# Research: sources/linux/include/dt-bindings/clock/stm32mp13-clks.h

## Purpose
Defines STM32MP13 clock IDs for oscillators, PLLs, buses, peripheral gates, kernel clocks, and SCMI aliases. In this repository snapshot it is a public devicetree binding header: it gives stable integer tokens that device tree sources and clock-provider drivers can share without embedding raw numbers. The file is declarative and contains no executable implementation.

## Important APIs/data structures
The exported API is the macro namespace, not C functions or structs. This file has 229 lines and 192 parsed public `#define` constants. Plain numeric IDs span `CK_HSE` = `0` through `STM32MP1_LAST_CLK` = `162`. The dominant macro groups are `CK_SCMI` (29), `PLL1` (4), `PLL2` (4), `PLL3` (4), `PLL4` (4), `CK_HSE` (2), `DTS` (2), `USART1` (2).

Representative constants: `CK_HSE` = `0`; `CK_CSI` = `1`; `CK_LSI` = `2`; `CK_LSE` = `3`; `CK_HSI` = `4`; `CK_SCMI_CKTIMG1` = `24`; `CK_SCMI_CKTIMG2` = `25`; `CK_SCMI_CKTIMG3` = `26`; `CK_SCMI_RTC` = `27`; `CK_SCMI_RTCAPB` = `28`. These constants form a flat ID table; any `*_NUM`, `*_MAX`, or `*_END` macros are boundary markers for provider array sizing or validation rather than clocks consumed directly.

## Control flow
There is no runtime control flow. The preprocessor flow is limited to the include guard (`#ifndef _DT_BINDINGS_STM32MP13_CLKS_H_`, `#define _DT_BINDINGS_STM32MP13_CLKS_H_`), optional includes, and a sequence of macro definitions. Consumers select a clock by placing the numeric macro in a `clocks` specifier or by using the same ID in a provider table; behavior is implemented outside this header.

## Dependencies
No source-level `#include` dependencies are present in this header. The leading metadata is `SPDX-License-Identifier: GPL-2.0-only OR BSD-3-Clause`. Because this report is scoped to the listed files only, downstream DTS and driver users are described as integration expectations rather than researched call sites.

## Integration points
The integration surface is the devicetree clock binding ABI for STM32 clock controller consumers and RCC clock IDs. The exact numeric values are externally visible: changing an existing value would desynchronize compiled device trees, dt-binding examples, and provider-side clock arrays. New constants should be appended or placed only where the hardware binding and provider implementation both expect the resulting index.

## Risks
The main risk is ID drift: reordering, renumbering, or deleting constants can silently bind a consumer to the wrong parent, gate, PLL, reset, or peripheral clock. Gaps in numbering may be intentional hardware/register alignment or compatibility padding, so automatic compaction would be unsafe. Alias and boundary macros require extra care because they may be used to size arrays or preserve deprecated names. Include-extending files also risk duplicate IDs if additions overlap the imported base namespace.

## Test/build signals
Useful validation signals are C preprocessing of this header, dt-binding schema checks that reference the clock provider, and kernel builds that include the corresponding clock driver. For this source-only review, the local signals are: the file exists at the requested path, has a single-inclusion guard, parses as a list of public macros, and has the expected source-level include relationships described above.
