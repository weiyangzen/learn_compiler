# Research: sources/linux/include/dt-bindings/clock/econet,en751221-scu.h

## Purpose
This header defines Econet EN751221 SCU clock IDs for PCIe, SPI, bus, CPU, and GSW clocks.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 5 binding macros. Early entries include `EN751221_CLK_PCIE`, `EN751221_CLK_SPI`, `EN751221_CLK_BUS`, `EN751221_CLK_CPU`, `EN751221_CLK_GSW`. Main macro groups are `EN751221_CLK`: `EN751221_CLK_PCIE`, `EN751221_CLK_SPI`, `EN751221_CLK_BUS`, `EN751221_CLK_CPU`. Numeric values span at least `EN751221_CLK_PCIE` = 0 through `EN751221_CLK_GSW` = 4. The split between `SCU0_` and `SCU1_` identifiers is part of the binding contract and mirrors separate SCU provider instances.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_DT_BINDINGS_CLOCK_ECONET_EN751221_SCU_H_`. The license marker is `SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause)`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

