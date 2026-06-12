# Research: sources/linux/include/dt-bindings/clock/aspeed,ast2700-scu.h

## Purpose
This header defines Device Tree clock and reset IDs for the Aspeed AST2700 SCU clock controllers. It separates SOC0 and SOC1 clock domains, gate IDs, and reset IDs so board DTS files can refer to the SCU clocks by stable symbolic names. Source comments identify this as binding constants and add context such as `Device Tree binding constants for AST2700 clock controller.`; `SOC0 clk`; `SOC0 clk-gate`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 148 binding macros. Early entries include `SCU0_CLKIN`, `SCU0_CLK_24M`, `SCU0_CLK_192M`, `SCU0_CLK_UART`, `SCU0_CLK_UART_DIV13`, `SCU0_CLK_PSP`, and the tail includes `SCU1_CLK_GATE_SLICLK`, `SCU1_CLK_GATE_E2MCLK`, `SCU1_CLK_GATE_PORTCUSB2CLK`, `SCU1_CLK_GATE_PORTDUSB2CLK`, `SCU1_CLK_GATE_LTPI1TXCLK`, `SCU1_CLK_I3C`. Main macro groups are `SCU1_CLK`: `SCU1_CLK_HPLL`, `SCU1_CLK_APLL`, `SCU1_CLK_APLL_DIV2`, `SCU1_CLK_APLL_DIV4`; `SCU0_CLK`: `SCU0_CLK_24M`, `SCU0_CLK_192M`, `SCU0_CLK_UART`, `SCU0_CLK_UART_DIV13`; `SCU0_CLKIN`: `SCU0_CLKIN`; `SCU1_CLKIN`: `SCU1_CLKIN`. Numeric values span at least `SCU0_CLKIN` = 0 through `SCU1_CLK_I3C` = 87. The split between `SCU0_` and `SCU1_` identifiers is part of the binding contract and mirrors separate SCU provider instances.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `__DT_BINDINGS_CLOCK_AST2700_H`. The license marker is `SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause)`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

