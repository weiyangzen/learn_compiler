# Research: sources/linux/include/dt-bindings/clock/qcom,ipq5018-cmn-pll.h

## Purpose
Defines the device-tree binding constants for the Qualcomm ipq5018 common PLL clock binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for networking PHY and Ethernet reference clocks; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `CMN PLL` for networking PHY and Ethernet reference clocks.
- Macro inventory: 4 parsed numeric IDs with dominant prefixes `IPQ5018` (4).
- Section structure: `CMN PLL core clock.`, `The output clocks from CMN PLL of IPQ5018.`.
- First exported IDs: `IPQ5018_CMN_PLL_CLK`=0, `IPQ5018_XO_24MHZ_CLK`=1, `IPQ5018_SLEEP_32KHZ_CLK`=2, `IPQ5018_ETH_50MHZ_CLK`=3. Last exported IDs: `IPQ5018_CMN_PLL_CLK`=0, `IPQ5018_XO_24MHZ_CLK`=1, `IPQ5018_SLEEP_32KHZ_CLK`=2, `IPQ5018_ETH_50MHZ_CLK`=3.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 1 sources/plls; 3 clocks. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `IPQ5018_CMN_PLL_CLK`=0; clocks: `IPQ5018_XO_24MHZ_CLK`=1, `IPQ5018_SLEEP_32KHZ_CLK`=2, `IPQ5018_ETH_50MHZ_CLK`=3.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_IPQ5018_CMN_PLL_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `CMN PLL core clock.`, `The output clocks from CMN PLL of IPQ5018.`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the CMN PLL provider and Ethernet/PHY clock consumers; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
The IDs appear as one contiguous-style namespace in the header; inserting new values in the middle would break ABI for existing device trees, so additions should append or use explicit reserved gaps.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. This header exports 4 numeric macros; numeric IDs span 0..3 in the exported macro lists.
