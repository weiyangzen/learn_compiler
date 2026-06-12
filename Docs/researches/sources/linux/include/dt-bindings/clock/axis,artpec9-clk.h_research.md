# Research: sources/linux/include/dt-bindings/clock/axis,artpec9-clk.h

## Purpose
This header defines ARTPEC-9 Device Tree clock IDs for shared PLLs, CPU/DSU clocks, bus clocks, display/media domains, and peripheral gates. It is the numeric ABI between ARTPEC-9 DTS files and the clock provider. Source comments identify this as binding constants and add context such as `Device Tree binding constants for ARTPEC-9 clock controller.`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 165 binding macros. Early entries include `CLK_FOUT_SHARED0_PLL`, `CLK_DOUT_SHARED0_DIV2`, `CLK_DOUT_SHARED0_DIV3`, `CLK_DOUT_SHARED0_DIV4`, `CLK_FOUT_SHARED1_PLL`, `CLK_DOUT_SHARED1_DIV2`, and the tail includes `CLK_GOUT_PERI_SPI0_PCLK`, `CLK_GOUT_PERI_SPI0_SCLK_SPI`, `CLK_GOUT_PERI_UART1_PCLK`, `CLK_GOUT_PERI_UART1_SCLK_UART`, `CLK_GOUT_PERI_UART2_PCLK`, `CLK_GOUT_PERI_UART2_SCLK_UART`. Main macro groups are `CLK_GOUT`: `CLK_GOUT_CPUCL_SHORTSTOP`, `CLK_GOUT_CPUCL_CLUSTER_CPU`, `CLK_GOUT_CPUCL_CSSYS_IPCLKPORT_ATCLK`, `CLK_GOUT_CPUCL_CSSYS_IPCLKPORT_PCLKDBG`; `CLK_DOUT`: `CLK_DOUT_SHARED0_DIV2`, `CLK_DOUT_SHARED0_DIV3`, `CLK_DOUT_SHARED0_DIV4`, `CLK_DOUT_SHARED1_DIV2`; `CLK_MOUT`: `CLK_MOUT_BUS_ACLK_USER`, `CLK_MOUT_CORE_ACLK_USER`, `CLK_MOUT_CPUCL_PLL0`, `CLK_MOUT_CPUCL_PLL_SCU`; `CLK_FOUT`: `CLK_FOUT_SHARED0_PLL`, `CLK_FOUT_SHARED1_PLL`, `CLK_FOUT_AUDIO_PLL`, `CLK_FOUT_CPUCL_PLL0`. Numeric values span at least `CLK_FOUT_SHARED0_PLL` = 1 through `CLK_GOUT_FSYS0_PWM_IPCLKPORT_I_PCLK_S0` = 41. The split between `SCU0_` and `SCU1_` identifiers is part of the binding contract and mirrors separate SCU provider instances.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_DT_BINDINGS_CLOCK_ARTPEC9_H`. The license marker is `SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause)`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

