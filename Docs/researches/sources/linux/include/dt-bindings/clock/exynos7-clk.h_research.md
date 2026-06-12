# Research: sources/linux/include/dt-bindings/clock/exynos7-clk.h

## Purpose
This header defines Samsung Exynos7 clock IDs for TOP, CCORE, PERIC, PERIS, FSYS, MFC, MSCL, and audio clock domains, including domain-specific terminal counts.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 172 binding macros. Early entries include `DOUT_ACLK_PERIS`, `DOUT_SCLK_BUS0_PLL`, `DOUT_SCLK_BUS1_PLL`, `DOUT_SCLK_CC_PLL`, `DOUT_SCLK_MFC_PLL`, `DOUT_ACLK_CCORE_133`, and the tail includes `SCLK_I2S`, `SCLK_PCM`, `PCLK_I2S`, `PCLK_PCM`, `ACLK_ADMA`, `AUD_NR_CLK`. Main macro groups are `CLK_SCLK`: `CLK_SCLK_UART0`, `CLK_SCLK_UART1`, `CLK_SCLK_UART2`, `CLK_SCLK_UART3`; `DOUT_SCLK`: `DOUT_SCLK_BUS0_PLL`, `DOUT_SCLK_BUS1_PLL`, `DOUT_SCLK_CC_PLL`, `DOUT_SCLK_MFC_PLL`; `DOUT_ACLK`: `DOUT_ACLK_PERIS`, `DOUT_ACLK_CCORE_133`, `DOUT_ACLK_MSCL_532`, `DOUT_ACLK_PERIC1`; `PHYCLK_UFS20`: `PHYCLK_UFS20_TX0_SYMBOL`, `PHYCLK_UFS20_RX0_SYMBOL`, `PHYCLK_UFS20_RX1_SYMBOL`, `PHYCLK_UFS20_RX1_SYMBOL_USER`; `CLK_ACLK`: `CLK_ACLK_PERIC0_66`, `CLK_ACLK_PERIC1_66`, `CLK_ACLK_FSYS0_200`, `CLK_ACLK_FSYS1_200`. Numeric values span at least `DOUT_ACLK_PERIS` = 1 through `MSCL_NR_CLK` = 33.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_DT_BINDINGS_CLOCK_EXYNOS7_H`. The license marker is `SPDX-License-Identifier: GPL-2.0`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays. Count or maximum macros are integration aids for provider array sizing and validation.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve. Provider tests should compare descriptor-array length against the count or max macro.

