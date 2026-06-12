# Research: sources/linux/include/dt-bindings/clock/fsd-clk.h

## Purpose
This header defines Samsung/Tesla FSD clock IDs consumed by DTS and the FSD clock driver. It covers PLL-derived outputs, CMU buses, FSYS, PERIC, MFC, CAM, and CSI clock ports. Source comments identify this as binding constants and add context such as `The constants defined in this header are being used in dts`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 127 binding macros. Early entries include `DOUT_CMU_PLL_SHARED0_DIV4`, `DOUT_CMU_PERIC_SHARED1DIV36`, `DOUT_CMU_PERIC_SHARED0DIV3_TBUCLK`, `DOUT_CMU_PERIC_SHARED0DIV20`, `DOUT_CMU_PERIC_SHARED1DIV4_DMACLK`, `DOUT_CMU_PLL_SHARED0_DIV6`, and the tail includes `CAM_CSI1_2_IPCLKPORT_I_PCLK`, `CAM_CSI1_3_IPCLKPORT_I_PCLK`, `CAM_CSI2_0_IPCLKPORT_I_PCLK`, `CAM_CSI2_1_IPCLKPORT_I_PCLK`, `CAM_CSI2_2_IPCLKPORT_I_PCLK`, `CAM_CSI2_3_IPCLKPORT_I_PCLK`. Main macro groups are `PERIC_PCLK`: `PERIC_PCLK_UART0`, `PERIC_PCLK_UART1`, `PERIC_PCLK_SPI0`, `PERIC_PCLK_SPI1`; `DOUT_CMU`: `DOUT_CMU_PLL_SHARED0_DIV4`, `DOUT_CMU_PERIC_SHARED1DIV36`, `DOUT_CMU_PERIC_SHARED0DIV3_TBUCLK`, `DOUT_CMU_PERIC_SHARED0DIV20`; `CAM_CSI0`: `CAM_CSI0_0_IPCLKPORT_I_ACLK`, `CAM_CSI0_1_IPCLKPORT_I_ACLK`, `CAM_CSI0_2_IPCLKPORT_I_ACLK`, `CAM_CSI0_3_IPCLKPORT_I_ACLK`; `CAM_CSI1`: `CAM_CSI1_0_IPCLKPORT_I_ACLK`, `CAM_CSI1_1_IPCLKPORT_I_ACLK`, `CAM_CSI1_2_IPCLKPORT_I_ACLK`, `CAM_CSI1_3_IPCLKPORT_I_ACLK`; `CAM_CSI2`: `CAM_CSI2_0_IPCLKPORT_I_ACLK`, `CAM_CSI2_1_IPCLKPORT_I_ACLK`, `CAM_CSI2_2_IPCLKPORT_I_ACLK`, `CAM_CSI2_3_IPCLKPORT_I_ACLK`. Numeric values span at least `DOUT_CMU_PLL_SHARED0_DIV4` = 1 through `PERIC_DOUT_RGMII_CLK` = 45. The Samsung-style CMU names encode clock type and domain in the macro name, which helps providers map IDs to mux/divider/gate tables.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_DT_BINDINGS_CLOCK_FSD_H`. The license marker is `SPDX-License-Identifier: GPL-2.0`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

