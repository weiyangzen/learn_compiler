# Research: sources/linux/include/dt-bindings/clock/exynos5433.h

## Purpose
This header defines Samsung Exynos5433 clock IDs across many CMU blocks, including TOP, CPIF, MIF, PERIC, FSYS, G2D, DISP, AUD, BUS, G3D, GSCL, APOLLO, ATLAS, MFC, HEVC, ISP, and CAM domains.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 1274 binding macros. Early entries include `CLK_FOUT_ISP_PLL`, `CLK_FOUT_AUD_PLL`, `CLK_MOUT_AUD_PLL`, `CLK_MOUT_ISP_PLL`, `CLK_MOUT_AUD_PLL_USER_T`, `CLK_MOUT_MPHY_PLL_USER`, and the tail includes `CLK_SCLK_ISP_MPWM`, `CLK_PCLK_DBG_ISP`, `CLK_ATCLK_ISP`, `CLK_SCLK_ISP_CA5`, `CLK_ACLK_SLIMSSS`, `CLK_PCLK_SLIMSSS`. Main macro groups are `CLK_ACLK`: `CLK_ACLK_PERIC_66`, `CLK_ACLK_PERIS_66`, `CLK_ACLK_FSYS_200`, `CLK_ACLK_G2D_266`; `CLK_PCLK`: `CLK_PCLK_PPMU_DREX1S3`, `CLK_PCLK_PPMU_DREX1S1`, `CLK_PCLK_PPMU_DREX1S0`, `CLK_PCLK_PPMU_DREX0S3`; `CLK_MOUT`: `CLK_MOUT_AUD_PLL`, `CLK_MOUT_ISP_PLL`, `CLK_MOUT_AUD_PLL_USER_T`, `CLK_MOUT_MPHY_PLL_USER`; `CLK_DIV`: `CLK_DIV_ACLK_FSYS_200`, `CLK_DIV_ACLK_IMEM_SSSX_266`, `CLK_DIV_ACLK_IMEM_200`, `CLK_DIV_ACLK_IMEM_266`; `CLK_SCLK`: `CLK_SCLK_MMC2_FSYS`, `CLK_SCLK_MMC1_FSYS`, `CLK_SCLK_MMC0_FSYS`, `CLK_SCLK_SPI4_PERIC`. Numeric values span at least `CLK_FOUT_ISP_PLL` = 1 through `CLK_SCLK_HDMI_SPDIF_DISP` = 253. The Samsung-style CMU names encode clock type and domain in the macro name, which helps providers map IDs to mux/divider/gate tables.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_DT_BINDINGS_CLOCK_EXYNOS5433_H`. The license marker is `SPDX-License-Identifier: GPL-2.0`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling. The large namespace makes off-by-one additions and duplicate numeric assignments easy to miss without dtbs/build coverage.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve. For the larger CMU-style headers, duplicate-value scans and DTS smoke tests across each clock domain are especially valuable.

