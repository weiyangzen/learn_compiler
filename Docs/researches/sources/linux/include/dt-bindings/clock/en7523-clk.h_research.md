# Research: sources/linux/include/dt-bindings/clock/en7523-clk.h

## Purpose
This header defines Airoha EN7523 clock IDs for GSW, EMI, bus, SLIC, SPI, NPU, crypto, PCIe, plus an EN7581 eMMC extension ID.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 9 binding macros. Early entries include `EN7523_CLK_GSW`, `EN7523_CLK_EMI`, `EN7523_CLK_BUS`, `EN7523_CLK_SLIC`, `EN7523_CLK_SPI`, `EN7523_CLK_NPU`, and the tail includes `EN7523_CLK_SLIC`, `EN7523_CLK_SPI`, `EN7523_CLK_NPU`, `EN7523_CLK_CRYPTO`, `EN7523_CLK_PCIE`, `EN7581_CLK_EMMC`. Main macro groups are `EN7523_CLK`: `EN7523_CLK_GSW`, `EN7523_CLK_EMI`, `EN7523_CLK_BUS`, `EN7523_CLK_SLIC`; `EN7581_CLK`: `EN7581_CLK_EMMC`. Numeric values span at least `EN7523_CLK_GSW` = 0 through `EN7581_CLK_EMMC` = 8.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `_DT_BINDINGS_CLOCK_AIROHA_EN7523_H_`. The license marker is `SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause)`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

