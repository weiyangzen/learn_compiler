# Research: sources/linux/include/dt-bindings/clock/cirrus,cs2000-cp.h

## Purpose
This header defines Cirrus CS2000-CP auxiliary output selector IDs. The macros identify the reference clock, input clock, output clock, and PLL lock signal exposed through the binding.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 4 binding macros. Early entries include `CS2000CP_AUX_OUTPUT_REF_CLK`, `CS2000CP_AUX_OUTPUT_CLK_IN`, `CS2000CP_AUX_OUTPUT_CLK_OUT`, `CS2000CP_AUX_OUTPUT_PLL_LOCK`. Main macro groups are `CS2000CP_AUX`: `CS2000CP_AUX_OUTPUT_REF_CLK`, `CS2000CP_AUX_OUTPUT_CLK_IN`, `CS2000CP_AUX_OUTPUT_CLK_OUT`, `CS2000CP_AUX_OUTPUT_PLL_LOCK`. Numeric values span at least `CS2000CP_AUX_OUTPUT_REF_CLK` = 0 through `CS2000CP_AUX_OUTPUT_PLL_LOCK` = 3.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `__DT_BINDINGS_CS2000CP_CLK_H`. The license marker is `SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause)`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

