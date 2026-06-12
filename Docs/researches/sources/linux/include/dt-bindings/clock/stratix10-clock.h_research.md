# Research: sources/linux/include/dt-bindings/clock/stratix10-clock.h

## Purpose
Defines Stratix 10 clock IDs for oscillator inputs, MPU/peripheral clocks, PLL outputs, gate clocks, and derived peripheral clocks. In this repository snapshot it is a public devicetree binding header: it gives stable integer tokens that device tree sources and clock-provider drivers can share without embedding raw numbers. The file is declarative and contains no executable implementation.

## Important APIs/data structures
The exported API is the macro namespace, not C functions or structs. This file has 86 lines and 65 parsed public `#define` constants. Plain numeric IDs span `STRATIX10_OSC1` = `0` through `STRATIX10_NUM_CLKS` = `64`. The dominant macro groups are `STRATIX10_MAIN` (11), `STRATIX10_PERI` (10), `STRATIX10_L4` (4), `STRATIX10_MPU` (4), `STRATIX10_S2F` (4), `STRATIX10_EMAC` (4), `STRATIX10_CS` (4), `STRATIX10_SDMMC` (3).

Representative constants: `STRATIX10_OSC1` = `0`; `STRATIX10_CB_INTOSC_HS_DIV2_CLK` = `1`; `STRATIX10_CB_INTOSC_LS_CLK` = `2`; `STRATIX10_F2S_FREE_CLK` = `3`; `STRATIX10_L4_SYS_FREE_CLK` = `4`; `STRATIX10_SPI_M_CLK` = `60`; `STRATIX10_NAND_CLK` = `61`; `STRATIX10_NAND_X_CLK` = `62`; `STRATIX10_NAND_ECC_CLK` = `63`; `STRATIX10_NUM_CLKS` = `64`. These constants form a flat ID table; any `*_NUM`, `*_MAX`, or `*_END` macros are boundary markers for provider array sizing or validation rather than clocks consumed directly.

## Control flow
There is no runtime control flow. The preprocessor flow is limited to the include guard (`#ifndef __STRATIX10_CLOCK_H`, `#define __STRATIX10_CLOCK_H`), optional includes, and a sequence of macro definitions. Consumers select a clock by placing the numeric macro in a `clocks` specifier or by using the same ID in a provider table; behavior is implemented outside this header.

## Dependencies
No source-level `#include` dependencies are present in this header. The leading metadata is `SPDX-License-Identifier: GPL-2.0`. Because this report is scoped to the listed files only, downstream DTS and driver users are described as integration expectations rather than researched call sites.

## Integration points
The integration surface is the devicetree clock binding ABI for Stratix 10 clock manager and peripheral clock IDs. The exact numeric values are externally visible: changing an existing value would desynchronize compiled device trees, dt-binding examples, and provider-side clock arrays. New constants should be appended or placed only where the hardware binding and provider implementation both expect the resulting index.

## Risks
The main risk is ID drift: reordering, renumbering, or deleting constants can silently bind a consumer to the wrong parent, gate, PLL, reset, or peripheral clock. Gaps in numbering may be intentional hardware/register alignment or compatibility padding, so automatic compaction would be unsafe. Alias and boundary macros require extra care because they may be used to size arrays or preserve deprecated names. Include-extending files also risk duplicate IDs if additions overlap the imported base namespace.

## Test/build signals
Useful validation signals are C preprocessing of this header, dt-binding schema checks that reference the clock provider, and kernel builds that include the corresponding clock driver. For this source-only review, the local signals are: the file exists at the requested path, has a single-inclusion guard, parses as a list of public macros, and has the expected source-level include relationships described above.
