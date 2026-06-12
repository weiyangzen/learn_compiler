# Research: sources/linux/include/dt-bindings/clock/exynos5250.h

## Purpose
This header defines Samsung Exynos5250 clock IDs for PLL roots, muxes, bus clocks, peripheral gates, storage, display, HDMI, camera, and audio-related clocks. Source comments identify this as binding constants and add context such as `Device Tree binding constants for Exynos5250 clock controller.`; `core clocks`; `gate for special clocks (sclk)`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 160 binding macros. Early entries include `CLK_FIN_PLL`, `CLK_FOUT_APLL`, `CLK_FOUT_MPLL`, `CLK_FOUT_BPLL`, `CLK_FOUT_GPLL`, `CLK_FOUT_CPLL`, and the tail includes `CLK_MOUT_GPLL`, `CLK_MOUT_ACLK200_DISP1_SUB`, `CLK_MOUT_ACLK300_DISP1_SUB`, `CLK_MOUT_APLL`, `CLK_MOUT_MPLL`, `CLK_MOUT_VPLLSRC`. Main macro groups are `CLK_SCLK`: `CLK_SCLK_CAM_BAYER`, `CLK_SCLK_CAM0`, `CLK_SCLK_CAM1`, `CLK_SCLK_GSCL_WA`; `CLK_SMMU`: `CLK_SMMU_GSCL0`, `CLK_SMMU_GSCL1`, `CLK_SMMU_GSCL2`, `CLK_SMMU_GSCL3`; `CLK_FOUT`: `CLK_FOUT_APLL`, `CLK_FOUT_MPLL`, `CLK_FOUT_BPLL`, `CLK_FOUT_GPLL`; `CLK_MOUT`: `CLK_MOUT_HDMI`, `CLK_MOUT_GPLL`, `CLK_MOUT_ACLK200_DISP1_SUB`, `CLK_MOUT_ACLK300_DISP1_SUB`; `CLK_DIV`: `CLK_DIV_ARM2`, `CLK_DIV_I2S1`, `CLK_DIV_I2S2`, `CLK_DIV_PCM0`. Numeric values span at least `CLK_FIN_PLL` = 1 through `CLK_MOUT_VPLLSRC` = 1030. The Samsung-style CMU names encode clock type and domain in the macro name, which helps providers map IDs to mux/divider/gate tables.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_DT_BINDINGS_CLOCK_EXYNOS_5250_H`. The license marker is `SPDX-License-Identifier: GPL-2.0`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

