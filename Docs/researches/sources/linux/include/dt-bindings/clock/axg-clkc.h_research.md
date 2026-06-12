# Research: sources/linux/include/dt-bindings/clock/axg-clkc.h

## Purpose
This header defines the main Amlogic Meson AXG clock tree IDs, including PLL outputs, fixed-factor clocks, muxes, dividers, gates, video clocks, and peripheral clocks. Source comments identify this as binding constants and add context such as `Meson-AXG clock tree IDs`.

## Important APIs/Data Structures
There are no C structs or functions; the API is the exported macro namespace. The file defines 136 binding macros. Early entries include `CLKID_SYS_PLL`, `CLKID_FIXED_PLL`, `CLKID_FCLK_DIV2`, `CLKID_FCLK_DIV3`, `CLKID_FCLK_DIV4`, `CLKID_FCLK_DIV5`, and the tail includes `CLKID_VCLK2_DIV12`, `CLKID_CTS_ENCL_SEL`, `CLKID_CTS_ENCL`, `CLKID_VDIN_MEAS_SEL`, `CLKID_VDIN_MEAS_DIV`, `CLKID_VDIN_MEAS`. Main macro groups are `CLKID_VCLK`: `CLKID_VCLK`, `CLKID_VCLK_SEL`, `CLKID_VCLK_INPUT`, `CLKID_VCLK_DIV`; `CLKID_VCLK2`: `CLKID_VCLK2`, `CLKID_VCLK2_SEL`, `CLKID_VCLK2_INPUT`, `CLKID_VCLK2_DIV`; `CLKID_FCLK`: `CLKID_FCLK_DIV2`, `CLKID_FCLK_DIV3`, `CLKID_FCLK_DIV4`, `CLKID_FCLK_DIV5`; `CLKID_PCIE`: `CLKID_PCIE_A`, `CLKID_PCIE_B`, `CLKID_PCIE_PLL`, `CLKID_PCIE_MUX`; `CLKID_SD`: `CLKID_SD_EMMC_B`, `CLKID_SD_EMMC_C`, `CLKID_SD_EMMC_B_CLK0`, `CLKID_SD_EMMC_C_CLK0`. Numeric values span at least `CLKID_SYS_PLL` = 0 through `CLKID_VDIN_MEAS` = 136. The `CLKID_*` namespace is a flat clock-provider output index list; consumers pass these values in `clocks` specifiers.

## Control Flow
There is no runtime control flow in the C sense. Inclusion exposes preprocessor constants; DTS preprocessing substitutes the symbolic names with integers, and at boot the clock framework/provider interprets those integers when consumers request clocks or resets. The effective flow is therefore include header, compile DTB with numeric specifiers, then provider lookup by index during device probing.

## Dependencies
It includes no other headers; the only build-time machinery is the C preprocessor and the Device Tree compiler path that preprocesses DTS files. The include guard is `__AXG_CLKC_H`. The license marker is `SPDX-License-Identifier: (GPL-2.0+ OR MIT)`.

## Integration Points
DTS and DTSI files use these macros in `clocks`, `assigned-clocks`, reset, or provider-specific clock specifier cells after including the dt-binding header. The corresponding clock/reset provider uses the same integer IDs to index descriptor tables, gate tables, reset maps, or PLL channel arrays. Because reset IDs appear in the same binding header, reset-controller consumers and clock-controller consumers share the same ABI source.

## Risks
Renumbering, deleting, or reusing an ID is a Device Tree ABI break because existing DTBs may already contain the integer value. Provider tables must stay aligned with every macro value; sparse ranges, reserved holes, and count macros need explicit handling. Mixed clock and reset IDs require provider code to keep separate clock and reset ranges clear.

## Test/Build Signals
Useful signals are successful preprocessing of DTS files that include this header, `make dtbs` coverage for boards using the provider, and a kernel build of the matching clock/reset driver so all referenced IDs resolve.

