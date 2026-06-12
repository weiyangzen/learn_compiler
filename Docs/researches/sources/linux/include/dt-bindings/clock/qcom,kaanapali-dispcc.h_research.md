# Research: sources/linux/include/dt-bindings/clock/qcom,kaanapali-dispcc.h

## Purpose
Defines the device-tree binding constants for the Qualcomm kaanapali display clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for MDSS/display clocks, power domains, and resets; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `DISP_CC` for MDSS/display clocks, power domains, and resets.
- Macro inventory: 94 parsed numeric IDs with dominant prefixes `DISP_CC` (94).
- Section structure: `DISP_CC clocks`, `DISP_CC power domains`, `DISP_CC resets`.
- First exported IDs: `DISP_CC_ESYNC0_CLK`=0, `DISP_CC_ESYNC0_CLK_SRC`=1, `DISP_CC_ESYNC1_CLK`=2, `DISP_CC_ESYNC1_CLK_SRC`=3. Last exported IDs: `DISP_CC_MDSS_CORE_INT2_GDSC`=1, `DISP_CC_MDSS_CORE_BCR`=0, `DISP_CC_MDSS_CORE_INT2_BCR`=1, `DISP_CC_MDSS_RSCC_BCR`=2.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 38 sources/plls; 50 clocks; 3 power domains; 3 resets. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `DISP_CC_ESYNC0_CLK_SRC`=1, `DISP_CC_ESYNC1_CLK_SRC`=3, `DISP_CC_MDSS_AHB_CLK_SRC`=7; clocks: `DISP_CC_ESYNC0_CLK`=0, `DISP_CC_ESYNC1_CLK`=2, `DISP_CC_MDSS_ACCU_SHIFT_CLK`=4; power domains: `DISP_CC_MDSS_NON_GDSC_AHB_CLK`=72, `DISP_CC_MDSS_CORE_GDSC`=0, `DISP_CC_MDSS_CORE_INT2_GDSC`=1; resets: `DISP_CC_MDSS_CORE_BCR`=0, `DISP_CC_MDSS_CORE_INT2_BCR`=1, `DISP_CC_MDSS_RSCC_BCR`=2.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_DISP_CC_KAANAPALI_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `DISP_CC clocks`, `DISP_CC power domains`, `DISP_CC resets`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the display clock controller, MDSS, DSI/DP byte/pixel clocks, and display GDSC consumers; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Reset IDs such as `DISP_CC_MDSS_CORE_BCR`=0, `DISP_CC_MDSS_CORE_INT2_BCR`=1 share the binding file with clock IDs and must be referenced through reset specifiers, not clock specifiers. Power-domain IDs such as `DISP_CC_MDSS_NON_GDSC_AHB_CLK`=72, `DISP_CC_MDSS_CORE_GDSC`=0 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Reset coverage should exercise deassert/assert paths for representative BCR/ARES IDs. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 94 numeric macros; numeric IDs span 0..88 in the exported macro lists.
