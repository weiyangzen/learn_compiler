# Research: sources/linux/include/dt-bindings/clock/stm32h7-clks.h

## Purpose
Defines STM32H7 clock IDs for domain prescalers, oscillators, PLL outputs, peripheral clocks, and maximum clock count. In this repository snapshot it is a public devicetree binding header: it gives stable integer tokens that device tree sources and clock-provider drivers can share without embedding raw numbers. The file is declarative and contains no executable implementation.

## Important APIs/data structures
The exported API is the macro namespace, not C functions or structs. This file has 165 lines and 151 parsed public `#define` constants. Plain numeric IDs span `SYS_D1CPRE` = `0` through `STM32H7_MAX_CLKS` = `166`. The dominant macro groups are `HSI` (3), `CSI` (3), `PLL1` (3), `PLL2` (3), `PLL3` (3), `SYS` (2), `HSE` (2), `HCLK` (1).

Representative constants: `SYS_D1CPRE` = `0`; `HCLK` = `1`; `PCLK1` = `2`; `PCLK2` = `3`; `PCLK3` = `4`; `LPTIM2_CK` = `162`; `I2C4_CK` = `163`; `SPI6_CK` = `164`; `LPUART1_CK` = `165`; `STM32H7_MAX_CLKS` = `166`. These constants form a flat ID table; any `*_NUM`, `*_MAX`, or `*_END` macros are boundary markers for provider array sizing or validation rather than clocks consumed directly.

## Control flow
There is no runtime control flow. The preprocessor flow is limited to the include guard (standard single-inclusion guard pattern not detected by the parser), optional includes, and a sequence of macro definitions. Consumers select a clock by placing the numeric macro in a `clocks` specifier or by using the same ID in a provider table; behavior is implemented outside this header.

## Dependencies
No source-level `#include` dependencies are present in this header. The leading metadata is `No SPDX line found in the leading lines.`. Because this report is scoped to the listed files only, downstream DTS and driver users are described as integration expectations rather than researched call sites.

## Integration points
The integration surface is the devicetree clock binding ABI for STM32 clock controller consumers and RCC clock IDs. The exact numeric values are externally visible: changing an existing value would desynchronize compiled device trees, dt-binding examples, and provider-side clock arrays. New constants should be appended or placed only where the hardware binding and provider implementation both expect the resulting index.

## Risks
The main risk is ID drift: reordering, renumbering, or deleting constants can silently bind a consumer to the wrong parent, gate, PLL, reset, or peripheral clock. Gaps in numbering may be intentional hardware/register alignment or compatibility padding, so automatic compaction would be unsafe. Alias and boundary macros require extra care because they may be used to size arrays or preserve deprecated names. Include-extending files also risk duplicate IDs if additions overlap the imported base namespace.

## Test/build signals
Useful validation signals are C preprocessing of this header, dt-binding schema checks that reference the clock provider, and kernel builds that include the corresponding clock driver. For this source-only review, the local signals are: the file exists at the requested path, has a single-inclusion guard, parses as a list of public macros, and has the expected source-level include relationships described above.
