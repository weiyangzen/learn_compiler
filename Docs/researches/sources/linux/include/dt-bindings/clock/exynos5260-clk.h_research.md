# Research: sources/linux/include/dt-bindings/clock/exynos5260-clk.h

## Purpose
This header defines Samsung Exynos5260 clock IDs grouped by CMU blocks and clock type. It covers top-level PLL/mux clocks, bus domains, multimedia domains, FSYS, peripheral, and ISP clocks. Source comments identify this as binding constants and add context such as `Provides Constants for Exynos5260 clocks.`; `Clock names: <cmu><type><IP>`; `List Of Clocks For CMU_TOP`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 388 binding macros. Early entries include `TOP_FOUT_DISP_PLL`, `TOP_FOUT_AUD_PLL`, `TOP_MOUT_AUDTOP_PLL_USER`, `TOP_MOUT_AUD_PLL`, `TOP_MOUT_DISP_PLL`, `TOP_MOUT_BUSTOP_PLL_USER`, and the tail includes `ISP_CLK_FIMC_FD`, `ISP_CLK_FIMC_DRC`, `ISP_CLK_CA5`, `ISP_SCLK_SPI0_EXT`, `ISP_SCLK_SPI1_EXT`, `ISP_SCLK_UART_EXT`. Main macro groups are `TOP_MOUT`: `TOP_MOUT_AUDTOP_PLL_USER`, `TOP_MOUT_AUD_PLL`, `TOP_MOUT_DISP_PLL`, `TOP_MOUT_BUSTOP_PLL_USER`; `PERI_CLK`: `PERI_CLK_WDT_KFC`, `PERI_CLK_WDT_EGL`, `PERI_CLK_HSIC3`, `PERI_CLK_HSIC2`; `TOP_DOUT`: `TOP_DOUT_ACLK_MFC_333`, `TOP_DOUT_ACLK_G2D_333`, `TOP_DOUT_SCLK_ISP1_SENSOR2_A`, `TOP_DOUT_SCLK_ISP1_SENSOR1_A`; `ISP_CLK`: `ISP_CLK_GIC`, `ISP_CLK_WDT`, `ISP_CLK_UART`, `ISP_CLK_SPI1`; `GSCL_CLK`: `GSCL_CLK_PIXEL_GSCL1`, `GSCL_CLK_PIXEL_GSCL0`, `GSCL_CLK_MSCL1`, `GSCL_CLK_MSCL0`. Numeric values span at least `TOP_FOUT_DISP_PLL` = 1 through `PHYCLK_USBDRD30_UDRD30_PHYCLOCK` = 124.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_DT_BINDINGS_CLK_EXYNOS5260_H`. The license marker is `SPDX-License-Identifier: GPL-2.0`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling. The large namespace makes off-by-one additions and duplicate numeric assignments easy to miss without dtbs/build coverage.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve. For the larger CMU-style headers, duplicate-value scans and DTS smoke tests across each clock domain are especially valuable.

