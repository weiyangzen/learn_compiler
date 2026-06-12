# Research: sources/linux/include/dt-bindings/clock/bm1880-clock.h

## Purpose
This header defines Bitmain BM1880 SoC clock IDs, including oscillator and PLL roots, CPU/AXI clocks, dividers, muxes, gates, and a terminal clock count. Source comments identify this as binding constants and add context such as `Device Tree binding constants for Bitmain BM1880 SoC`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 70 binding macros. Early entries include `BM1880_CLK_OSC`, `BM1880_CLK_MPLL`, `BM1880_CLK_SPLL`, `BM1880_CLK_FPLL`, `BM1880_CLK_DDRPLL`, `BM1880_CLK_A53`, and the tail includes `BM1880_CLK_AXI5`, `BM1880_CLK_DIV_0_AXI6`, `BM1880_CLK_DIV_1_AXI6`, `BM1880_CLK_MUX_AXI6`, `BM1880_CLK_AXI6`, `BM1880_NR_CLKS`. Main macro groups are `BM1880_CLK`: `BM1880_CLK_OSC`, `BM1880_CLK_MPLL`, `BM1880_CLK_SPLL`, `BM1880_CLK_FPLL`; `BM1880_NR`: `BM1880_NR_CLKS`. Numeric values span at least `BM1880_CLK_OSC` = 0 through `BM1880_NR_CLKS` = 69.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `__DT_BINDINGS_CLOCK_BM1880_H`. The license marker is `SPDX-License-Identifier: GPL-2.0+`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays. Count or maximum macros are integration aids for provider array sizing and validation.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve. Provider tests should compare descriptor-array length against the count or max macro.

