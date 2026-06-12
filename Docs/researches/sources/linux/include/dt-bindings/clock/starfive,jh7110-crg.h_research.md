# Research: sources/linux/include/dt-bindings/clock/starfive,jh7110-crg.h

## Purpose
Defines JH7110 CRG IDs split by PLL, system, always-on, system reset, always-on reset, STG, ISP, VOUT, and related reset spaces. In this repository snapshot it is a public devicetree binding header: it gives stable integer tokens that device tree sources and clock-provider drivers can share without embedding raw numbers. The file is declarative and contains no executable implementation.

## Important APIs/data structures
The exported API is the macro namespace, not C functions or structs. This file has 301 lines and 274 parsed public `#define` constants. Plain numeric IDs span `JH7110_AONCLK_OSC_DIV4` = `0` through `JH7110_SYSCLK_END` = `190`. The dominant macro groups are `JH7110_SYSCLK` (191), `JH7110_STGCLK` (30), `JH7110_VOUTCLK` (19), `JH7110_AONCLK` (15), `JH7110_ISPCLK` (15), `JH7110_PLLCLK` (4).

Representative constants: `JH7110_PLLCLK_PLL0_OUT` = `0`; `JH7110_PLLCLK_PLL1_OUT` = `1`; `JH7110_PLLCLK_PLL2_OUT` = `2`; `JH7110_PLLCLK_END` = `3`; `JH7110_SYSCLK_CPU_ROOT` = `0`; `JH7110_VOUTCLK_MIPITX_DPHY_TXESC` = `14`; `JH7110_VOUTCLK_HDMI_TX_MCLK` = `15`; `JH7110_VOUTCLK_HDMI_TX_BCLK` = `16`; `JH7110_VOUTCLK_HDMI_TX_SYS` = `17`; `JH7110_VOUTCLK_END` = `18`. These constants form a flat ID table; any `*_NUM`, `*_MAX`, or `*_END` macros are boundary markers for provider array sizing or validation rather than clocks consumed directly.

## Control flow
There is no runtime control flow. The preprocessor flow is limited to the include guard (`#ifndef __DT_BINDINGS_CLOCK_STARFIVE_JH7110_CRG_H__`, `#define __DT_BINDINGS_CLOCK_STARFIVE_JH7110_CRG_H__`), optional includes, and a sequence of macro definitions. Consumers select a clock by placing the numeric macro in a `clocks` specifier or by using the same ID in a provider table; behavior is implemented outside this header.

## Dependencies
No source-level `#include` dependencies are present in this header. The leading metadata is `SPDX-License-Identifier: GPL-2.0 OR MIT`. Because this report is scoped to the listed files only, downstream DTS and driver users are described as integration expectations rather than researched call sites.

## Integration points
The integration surface is the devicetree clock binding ABI for JH7100/JH7110 clock controller domains and consumers. The exact numeric values are externally visible: changing an existing value would desynchronize compiled device trees, dt-binding examples, and provider-side clock arrays. New constants should be appended or placed only where the hardware binding and provider implementation both expect the resulting index.

## Risks
The main risk is ID drift: reordering, renumbering, or deleting constants can silently bind a consumer to the wrong parent, gate, PLL, reset, or peripheral clock. Gaps in numbering may be intentional hardware/register alignment or compatibility padding, so automatic compaction would be unsafe. Alias and boundary macros require extra care because they may be used to size arrays or preserve deprecated names. Include-extending files also risk duplicate IDs if additions overlap the imported base namespace.

## Test/build signals
Useful validation signals are C preprocessing of this header, dt-binding schema checks that reference the clock provider, and kernel builds that include the corresponding clock driver. For this source-only review, the local signals are: the file exists at the requested path, has a single-inclusion guard, parses as a list of public macros, and has the expected source-level include relationships described above.
