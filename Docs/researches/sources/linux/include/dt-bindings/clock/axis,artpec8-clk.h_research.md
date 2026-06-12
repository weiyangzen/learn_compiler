# Research: sources/linux/include/dt-bindings/clock/axis,artpec8-clk.h

## Purpose
This header defines ARTPEC-8 Device Tree clock IDs across shared PLL outputs, core buses, CPU cluster clocks, media/display clocks, and peripheral gates. The namespace is shared with a Samsung-style CMU provider. Source comments identify this as binding constants and add context such as `Device Tree binding constants for ARTPEC-8 clock controller.`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 141 binding macros. Early entries include `CLK_FOUT_SHARED0_PLL`, `CLK_DOUT_SHARED0_DIV2`, `CLK_DOUT_SHARED0_DIV3`, `CLK_DOUT_SHARED0_DIV4`, `CLK_FOUT_SHARED1_PLL`, `CLK_DOUT_SHARED1_DIV2`, and the tail includes `CLK_GOUT_PERI_I2SSC1_IPCLKPORT_CLK_HST`, `CLK_GOUT_PERI_AUDIO_OUT_IPCLKPORT_CLK`, `CLK_GOUT_PERI_I2SSC0_IPCLKPORT_CLK`, `CLK_GOUT_PERI_I2SSC1_IPCLKPORT_CLK`, `CLK_GOUT_PERI_DMA4DSIM_IPCLKPORT_CLK_APB_CLK`, `CLK_GOUT_PERI_DMA4DSIM_IPCLKPORT_CLK_AXI_CLK`. Main macro groups are `CLK_DOUT`: `CLK_DOUT_SHARED0_DIV2`, `CLK_DOUT_SHARED0_DIV3`, `CLK_DOUT_SHARED0_DIV4`, `CLK_DOUT_SHARED1_DIV2`; `CLK_GOUT`: `CLK_GOUT_CPUCL_CLUSTER_CPU`, `CLK_GOUT_CPUCL_SHORTSTOP`, `CLK_GOUT_CPUCL_CSSYS_IPCLKPORT_PCLKDBG`, `CLK_GOUT_CPUCL_CSSYS_IPCLKPORT_ATCLK`; `CLK_MOUT`: `CLK_MOUT_BUS_ACLK_USER`, `CLK_MOUT_BUS_DLP_USER`, `CLK_MOUT_CORE_ACLK_USER`, `CLK_MOUT_CORE_DLP_USER`; `CLK_FOUT`: `CLK_FOUT_SHARED0_PLL`, `CLK_FOUT_SHARED1_PLL`, `CLK_FOUT_AUDIO_PLL`, `CLK_FOUT_CPUCL_PLL`. Numeric values span at least `CLK_FOUT_SHARED0_PLL` = 1 through `CLK_GOUT_FSYS_QSPI_IPCLKPORT_SSI_CLK` = 46. The Samsung-style CMU names encode clock type and domain in the macro name, which helps providers map IDs to mux/divider/gate tables.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_DT_BINDINGS_CLOCK_ARTPEC8_H`. The license marker is `SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause)`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

