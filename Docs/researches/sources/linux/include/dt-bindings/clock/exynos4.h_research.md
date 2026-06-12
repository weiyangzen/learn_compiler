# Research: sources/linux/include/dt-bindings/clock/exynos4.h

## Purpose
This header defines Samsung Exynos4 clock-controller IDs for core clocks, PLLs, bus clocks, peripheral gates, media/display/camera clocks, and ISP-specific clocks. Source comments identify this as binding constants and add context such as `Device Tree binding constants for Exynos4 clock controller.`; `core clocks`; `gate for special clocks (sclk)`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 248 binding macros. Early entries include `CLK_XXTI`, `CLK_XUSBXTI`, `CLK_FIN_PLL`, `CLK_FOUT_APLL`, `CLK_FOUT_MPLL`, `CLK_FOUT_EPLL`, and the tail includes `CLK_ISP_SPI0_ISP`, `CLK_ISP_SPI1_ISP`, `CLK_ISP_DIV_ISP0`, `CLK_ISP_DIV_ISP1`, `CLK_ISP_DIV_MCUISP0`, `CLK_ISP_DIV_MCUISP1`. Main macro groups are `CLK_SCLK`: `CLK_SCLK_APLL`, `CLK_SCLK_MPLL`, `CLK_SCLK_EPLL`, `CLK_SCLK_VPLL`; `CLK_ISP`: `CLK_ISP_FIMC_ISP`, `CLK_ISP_FIMC_DRC`, `CLK_ISP_FIMC_FD`, `CLK_ISP_FIMC_LITE0`; `CLK_MOUT`: `CLK_MOUT_MPLL_USER_T`, `CLK_MOUT_MPLL_USER_C`, `CLK_MOUT_CORE`, `CLK_MOUT_APLL`; `CLK_SMMU`: `CLK_SMMU_FIMC0`, `CLK_SMMU_FIMC1`, `CLK_SMMU_FIMC2`, `CLK_SMMU_FIMC3`; `CLK_DIV`: `CLK_DIV_ACLK200`, `CLK_DIV_ACLK400_MCUISP`, `CLK_DIV_ACP`, `CLK_DIV_DMC`. Numeric values span at least `CLK_XXTI` = 1 through `CLK_DIV_CORE2` = 461.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_DT_BINDINGS_CLOCK_EXYNOS_4_H`. The license marker is `SPDX-License-Identifier: GPL-2.0`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve. For the larger CMU-style headers, duplicate-value scans and DTS smoke tests across each clock domain are especially valuable.

