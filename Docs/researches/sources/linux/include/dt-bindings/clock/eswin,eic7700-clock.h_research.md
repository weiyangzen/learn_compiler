# Research: sources/linux/include/dt-bindings/clock/eswin,eic7700-clock.h

## Purpose
This header defines ESWIN EIC7700 clock-controller IDs for crystal and PLL roots, fixed-factor clocks, muxes, dividers, gates, and peripheral/domain clocks used by the SoC DTS. Source comments identify this as binding constants and add context such as `Device Tree binding constants for EIC7700 clock controller.`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 268 binding macros. Early entries include `EIC7700_CLK_XTAL_32K`, `EIC7700_CLK_PLL_CPU`, `EIC7700_CLK_SPLL0_FOUT1`, `EIC7700_CLK_SPLL0_FOUT2`, `EIC7700_CLK_SPLL0_FOUT3`, `EIC7700_CLK_SPLL1_FOUT1`, and the tail includes `EIC7700_CLK_FIXED_FACTOR_HSP_RMII_REF_DIV6`, `EIC7700_CLK_DIV_NOC_WDREF_DYNM`, `EIC7700_CLK_GATE_DDR0_TRACE`, `EIC7700_CLK_GATE_DDR1_TRACE`, `EIC7700_CLK_GATE_RNOC_NSP`, `EIC7700_CLK_GATE_NOC_WDREF`. Main macro groups are `EIC7700_CLK`: `EIC7700_CLK_XTAL_32K`, `EIC7700_CLK_PLL_CPU`, `EIC7700_CLK_SPLL0_FOUT1`, `EIC7700_CLK_SPLL0_FOUT2`. Numeric values span at least `EIC7700_CLK_XTAL_32K` = 0 through `EIC7700_CLK_GATE_NOC_WDREF` = 267.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_DT_BINDINGS_ESWIN_EIC7700_CLOCK_H_`. The license marker is `SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause)`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling. The large namespace makes off-by-one additions and duplicate numeric assignments easy to miss without dtbs/build coverage.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve. For the larger CMU-style headers, duplicate-value scans and DTS smoke tests across each clock domain are especially valuable.

