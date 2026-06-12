# Research: sources/linux/include/dt-bindings/clock/qcom,kaanapali-cambistmclkcc.h

## Purpose
Defines the device-tree binding constants for the Qualcomm kaanapali camera BIST MCLK controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for camera test master-clock outputs and PLL controls; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `CAM_BIST_MCLK_CC` for camera test master-clock outputs and PLL controls.
- Macro inventory: 22 parsed numeric IDs with dominant prefixes `CAM_BIST` (22).
- Section structure: `CAM_BIST_MCLK_CC clocks`.
- First exported IDs: `CAM_BIST_MCLK_CC_DEBUG_CLK`=0, `CAM_BIST_MCLK_CC_DEBUG_DIV_CLK_SRC`=1, `CAM_BIST_MCLK_CC_MCLK0_CLK`=2, `CAM_BIST_MCLK_CC_MCLK0_CLK_SRC`=3. Last exported IDs: `CAM_BIST_MCLK_CC_PLL0`=18, `CAM_BIST_MCLK_CC_PLL_TEST_CLK`=19, `CAM_BIST_MCLK_CC_PLL_TEST_DIV_CLK_SRC`=20, `CAM_BIST_MCLK_CC_SLEEP_CLK`=21.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 12 sources/plls; 10 clocks. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `CAM_BIST_MCLK_CC_DEBUG_DIV_CLK_SRC`=1, `CAM_BIST_MCLK_CC_MCLK0_CLK_SRC`=3, `CAM_BIST_MCLK_CC_MCLK1_CLK_SRC`=5; clocks: `CAM_BIST_MCLK_CC_DEBUG_CLK`=0, `CAM_BIST_MCLK_CC_MCLK0_CLK`=2, `CAM_BIST_MCLK_CC_MCLK1_CLK`=4.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_CAM_BIST_MCLK_CC_KAANAPALI_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `CAM_BIST_MCLK_CC clocks`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the camera clock controller, sensor MCLK, CAMNOC, CSIPHY, TFE/OFE/BPS/IPE, and camera power-domain consumers; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
The IDs appear as one contiguous-style namespace in the header; inserting new values in the middle would break ABI for existing device trees, so additions should append or use explicit reserved gaps.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. This header exports 22 numeric macros; numeric IDs span 0..21 in the exported macro lists.
