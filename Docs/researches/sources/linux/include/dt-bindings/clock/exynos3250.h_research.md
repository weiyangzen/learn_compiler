# Research: sources/linux/include/dt-bindings/clock/exynos3250.h

## Purpose
This header defines Samsung Exynos3250 clock IDs for main CMU domains, PLLs, muxes, dividers, gates, camera, display, MFC, G3D, and ISP clocks. Source comments identify this as binding constants and add context such as `Device Tree binding constants for Samsung Exynos3250 clock controllers.`; `Let each exported clock get a unique index, which is used on DT-enabled`; `platforms to lookup the clock from a clock specifier. These indices are`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 282 binding macros. Early entries include `CLK_OSCSEL`, `CLK_FIN_PLL`, `CLK_FOUT_APLL`, `CLK_FOUT_VPLL`, `CLK_FOUT_UPLL`, `CLK_FOUT_MPLL`, and the tail includes `CLK_SCALERC`, `CLK_SPI1_ISP`, `CLK_SPI0_ISP`, `CLK_SMMU_ISPCX`, `CLK_ASYNCAXIM`, `CLK_SCLK_MPWM_ISP`. Main macro groups are `CLK_DIV`: `CLK_DIV_GPL`, `CLK_DIV_GDL`, `CLK_DIV_GPR`, `CLK_DIV_GDR`; `CLK_MOUT`: `CLK_MOUT_MPLL_USER_L`, `CLK_MOUT_GDL`, `CLK_MOUT_MPLL_USER_R`, `CLK_MOUT_GDR`; `CLK_SCLK`: `CLK_SCLK_JPEG`, `CLK_SCLK_M2MSCALER`, `CLK_SCLK_GSCALER1`, `CLK_SCLK_GSCALER0`; `CLK_QE`: `CLK_QE_CH1_LCD`, `CLK_QE_CH0_LCD`, `CLK_QE_LITE1`, `CLK_QE_LITE0`; `CLK_SMMU`: `CLK_SMMU_LITE1`, `CLK_SMMU_LITE0`, `CLK_SMMU_FD`, `CLK_SMMU_DRC`. Numeric values span at least `CLK_OSCSEL` = 1 through `CLK_SCLK_MMC2` = 249. The Samsung-style CMU names encode clock type and domain in the macro name, which helps providers map IDs to mux/divider/gate tables.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_DT_BINDINGS_CLOCK_SAMSUNG_EXYNOS3250_CLOCK_H`. The license marker is `SPDX-License-Identifier: GPL-2.0`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling. The large namespace makes off-by-one additions and duplicate numeric assignments easy to miss without dtbs/build coverage.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve. For the larger CMU-style headers, duplicate-value scans and DTS smoke tests across each clock domain are especially valuable.

