# Research: sources/linux/include/dt-bindings/clock/qcom,kaanapali-camcc.h

## Purpose
Defines the device-tree binding constants for the Qualcomm kaanapali camera clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for camera top, camnoc, sensor, TFE/OFE, BPS, and IPE clocks; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `CAM_CC` for camera top, camnoc, sensor, TFE/OFE, BPS, and IPE clocks.
- Macro inventory: 132 parsed numeric IDs with dominant prefixes `CAM_CC` (132).
- Section structure: `CAM_CC clocks`, `CAM_CC power domains`, `CAM_CC resets`.
- First exported IDs: `CAM_CC_CAM_TOP_AHB_CLK`=0, `CAM_CC_CAM_TOP_FAST_AHB_CLK`=1, `CAM_CC_CAMNOC_DCD_XO_CLK`=2, `CAM_CC_CAMNOC_NRT_AXI_CLK`=3. Last exported IDs: `CAM_CC_QDSS_DEBUG_BCR`=4, `CAM_CC_TFE_0_BCR`=5, `CAM_CC_TFE_1_BCR`=6, `CAM_CC_TFE_2_BCR`=7.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 45 sources/plls; 72 clocks; 7 power domains; 8 resets. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `CAM_CC_CAMNOC_RT_AXI_CLK_SRC`=8, `CAM_CC_CCI_0_CLK_SRC`=15, `CAM_CC_CCI_1_CLK_SRC`=17; clocks: `CAM_CC_CAM_TOP_AHB_CLK`=0, `CAM_CC_CAM_TOP_FAST_AHB_CLK`=1, `CAM_CC_CAMNOC_DCD_XO_CLK`=2; power domains: `CAM_CC_GDSC_CLK`=49, `CAM_CC_IPE_0_GDSC`=0, `CAM_CC_OFE_GDSC`=1; resets: `CAM_CC_DRV_BCR`=0, `CAM_CC_ICP_BCR`=1, `CAM_CC_IPE_0_BCR`=2.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_CAM_CC_KAANAPALI_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `CAM_CC clocks`, `CAM_CC power domains`, `CAM_CC resets`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the camera clock controller, sensor MCLK, CAMNOC, CSIPHY, TFE/OFE/BPS/IPE, and camera power-domain consumers; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Reset IDs such as `CAM_CC_DRV_BCR`=0, `CAM_CC_ICP_BCR`=1 share the binding file with clock IDs and must be referenced through reset specifiers, not clock specifiers. Power-domain IDs such as `CAM_CC_GDSC_CLK`=49, `CAM_CC_IPE_0_GDSC`=0 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Reset coverage should exercise deassert/assert paths for representative BCR/ARES IDs. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 132 numeric macros; numeric IDs span 0..117 in the exported macro lists.
