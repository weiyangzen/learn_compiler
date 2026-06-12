# Research: sources/linux/include/dt-bindings/clock/exynos5420.h

## Purpose
This header defines Samsung Exynos5420 clock IDs for PLL roots, muxes, dividers, bus clocks, peripheral gates, display/media/camera/ISP, memory interface, and CDREX clocks. Source comments identify this as binding constants and add context such as `Device Tree binding constants for Exynos5420 clock controller.`; `core clocks`; `gate for special clocks (sclk)`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 251 binding macros. Early entries include `CLK_FIN_PLL`, `CLK_FOUT_APLL`, `CLK_FOUT_CPLL`, `CLK_FOUT_DPLL`, `CLK_FOUT_EPLL`, `CLK_FOUT_RPLL`, and the tail includes `CLK_DOUT_CCLK_DREX0`, `CLK_DOUT_CLK2X_PHY0`, `CLK_DOUT_PCLK_CORE_MEM`, `CLK_FF_DOUT_SPLL2`, `CLK_DOUT_PCLK_DREX0`, `CLK_DOUT_PCLK_DREX1`. Main macro groups are `CLK_SCLK`: `CLK_SCLK_UART0`, `CLK_SCLK_UART1`, `CLK_SCLK_UART2`, `CLK_SCLK_UART3`; `CLK_DOUT`: `CLK_DOUT_PIXEL`, `CLK_DOUT_ACLK400_WCORE`, `CLK_DOUT_ACLK400_ISP`, `CLK_DOUT_ACLK400_MSCL`; `CLK_MOUT`: `CLK_MOUT_HDMI`, `CLK_MOUT_G3D`, `CLK_MOUT_VPLL`, `CLK_MOUT_MAUDIO0`; `CLK_SMMU`: `CLK_SMMU_MSCL0`, `CLK_SMMU_MSCL1`, `CLK_SMMU_MSCL2`, `CLK_SMMU_MFCL`; `CLK_FOUT`: `CLK_FOUT_APLL`, `CLK_FOUT_CPLL`, `CLK_FOUT_DPLL`, `CLK_FOUT_EPLL`. Numeric values span at least `CLK_FIN_PLL` = 1 through `CLK_DOUT_PCLK_DREX1` = 799.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_DT_BINDINGS_CLOCK_EXYNOS_5420_H`. The license marker is `SPDX-License-Identifier: GPL-2.0`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling. The large namespace makes off-by-one additions and duplicate numeric assignments easy to miss without dtbs/build coverage.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve. For the larger CMU-style headers, duplicate-value scans and DTS smoke tests across each clock domain are especially valuable.

