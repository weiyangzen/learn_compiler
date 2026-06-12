# Research: sources/linux/include/dt-bindings/clock/google,gs101.h

## Purpose
This header defines Google GS101 clock IDs across top-level PLLs, muxes, dividers, gates, bus domains, peripheral CMUs, G2D/G3D, display, GSACORE, HSI, MFC, and PERIC domains. Source comments identify this as binding constants and add context such as `Device Tree binding constants for Google gs101 clock controller.`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 639 binding macros. Early entries include `CLK_FOUT_SHARED0_PLL`, `CLK_FOUT_SHARED1_PLL`, `CLK_FOUT_SHARED2_PLL`, `CLK_FOUT_SHARED3_PLL`, `CLK_FOUT_SPARE_PLL`, `CLK_MOUT_PLL_SHARED0`, and the tail includes `CLK_GOUT_PERIC1_CLK_PERIC1_USI10_USI_CLK`, `CLK_GOUT_PERIC1_CLK_PERIC1_USI11_USI_CLK`, `CLK_GOUT_PERIC1_CLK_PERIC1_USI12_USI_CLK`, `CLK_GOUT_PERIC1_CLK_PERIC1_USI13_USI_CLK`, `CLK_GOUT_PERIC1_CLK_PERIC1_USI9_USI_CLK`, `CLK_GOUT_PERIC1_SYSREG_PERIC1_PCLK`. Main macro groups are `CLK_GOUT`: `CLK_GOUT_CMU_BUS0_BOOST`, `CLK_GOUT_CMU_BUS1_BOOST`, `CLK_GOUT_CMU_BUS2_BOOST`, `CLK_GOUT_CMU_CORE_BOOST`; `CLK_MOUT`: `CLK_MOUT_PLL_SHARED0`, `CLK_MOUT_PLL_SHARED1`, `CLK_MOUT_PLL_SHARED2`, `CLK_MOUT_PLL_SHARED3`; `CLK_DOUT`: `CLK_DOUT_CMU_BO_BUS`, `CLK_DOUT_CMU_BUS0_BUS`, `CLK_DOUT_CMU_BUS1_BUS`, `CLK_DOUT_CMU_BUS2_BUS`; `CLK_FOUT`: `CLK_FOUT_SHARED0_PLL`, `CLK_FOUT_SHARED1_PLL`, `CLK_FOUT_SHARED2_PLL`, `CLK_FOUT_SHARED3_PLL`; `CLK_APM`: `CLK_APM_PLL_DIV2_APM`, `CLK_APM_PLL_DIV4_APM`, `CLK_APM_PLL_DIV16_APM`. Numeric values span at least `CLK_FOUT_SHARED0_PLL` = 1 through `CLK_GOUT_CMU_TPU_UART` = 223. The Samsung-style CMU names encode clock type and domain in the macro name, which helps providers map IDs to mux/divider/gate tables.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_DT_BINDINGS_CLOCK_GOOGLE_GS101_H`. The license marker is `SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause)`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling. The large namespace makes off-by-one additions and duplicate numeric assignments easy to miss without dtbs/build coverage.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve. For the larger CMU-style headers, duplicate-value scans and DTS smoke tests across each clock domain are especially valuable.

