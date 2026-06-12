# Research: sources/linux/include/dt-bindings/clock/axis,artpec6-clkctrl.h

## Purpose
This header defines ARTPEC-6 clock-controller indices for CPU, NAND, Ethernet, DMA, I2S, UART, I2C, SPI, timers, and debug clocks. The count macro documents the array size expected by the provider. Source comments identify this as binding constants and add context such as `ARTPEC-6 clock controller indexes`; `This must be the highest clock index plus one.`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 21 binding macros. Early entries include `ARTPEC6_CLK_CPU`, `ARTPEC6_CLK_CPU_PERIPH`, `ARTPEC6_CLK_NAND_CLKA`, `ARTPEC6_CLK_NAND_CLKB`, `ARTPEC6_CLK_ETH_ACLK`, `ARTPEC6_CLK_DMA_ACLK`, and the tail includes `ARTPEC6_CLK_SPI_PCLK`, `ARTPEC6_CLK_SPI_SSPCLK`, `ARTPEC6_CLK_SYS_TIMER`, `ARTPEC6_CLK_FRACDIV_IN`, `ARTPEC6_CLK_DBG_PCLK`, `ARTPEC6_CLK_NUMCLOCKS`. Main macro groups are `ARTPEC6_CLK`: `ARTPEC6_CLK_CPU`, `ARTPEC6_CLK_CPU_PERIPH`, `ARTPEC6_CLK_NAND_CLKA`, `ARTPEC6_CLK_NAND_CLKB`. Numeric values span at least `ARTPEC6_CLK_CPU` = 0 through `ARTPEC6_CLK_NUMCLOCKS` = 20. The `*_CLKCTRL_INDEX(offset)` helper maps register offsets into binding IDs, so the arithmetic is part of the Device Tree ABI.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `DT_BINDINGS_CLK_ARTPEC6_CLKCTRL_H`. The license marker is `SPDX-License-Identifier: GPL-2.0-only`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays. Count or maximum macros are integration aids for provider array sizing and validation.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve. Provider tests should compare descriptor-array length against the count or max macro.

