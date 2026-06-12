# Research: sources/linux/include/dt-bindings/clock/ast2600-clock.h

## Purpose
This header publishes the AST2600 clock-gate and reset identifiers consumed by AST2600 Device Tree nodes and the matching clock/reset provider. It distinguishes gate IDs, generated clock IDs, and reset IDs that are not modeled as gate-plus-reset pairs. Source comments identify this as binding constants and add context such as `Only list resets here that are not part of a clock gate + reset pair`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 107 binding macros. Early entries include `ASPEED_CLK_GATE_ECLK`, `ASPEED_CLK_GATE_GCLK`, `ASPEED_CLK_GATE_MCLK`, `ASPEED_CLK_GATE_VCLK`, `ASPEED_CLK_GATE_BCLK`, `ASPEED_CLK_GATE_DCLK`, and the tail includes `ASPEED_RESET_MAC2`, `ASPEED_RESET_MAC1`, `ASPEED_RESET_PCI_DP`, `ASPEED_RESET_HACE`, `ASPEED_RESET_AHB`, `ASPEED_RESET_SDRAM`. Main macro groups are `ASPEED_CLK`: `ASPEED_CLK_GATE_ECLK`, `ASPEED_CLK_GATE_GCLK`, `ASPEED_CLK_GATE_MCLK`, `ASPEED_CLK_GATE_VCLK`; `ASPEED_RESET`: `ASPEED_RESET_ADC`, `ASPEED_RESET_JTAG_MASTER2`, `ASPEED_RESET_MAC4`, `ASPEED_RESET_MAC3`. Numeric values span at least `ASPEED_CLK_GATE_ECLK` = 0 through `ASPEED_CLK_FSI` = 72. The `ASPEED_CLK_*` and `ASPEED_RESET_*` names are shared with Aspeed clock/reset providers and must remain numerically stable.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `DT_BINDINGS_AST2600_CLOCK_H`. The license marker is `SPDX-License-Identifier: GPL-2.0-or-later OR MIT`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays. Because reset IDs appear in the same binding header, reset-controller consumers and clock-controller consumers share the same ABI source.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling. Mixed clock and reset IDs require provider code to keep separate clock and reset ranges clear.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

