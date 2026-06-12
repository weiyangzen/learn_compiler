# Research: sources/linux/include/dt-bindings/clock/qcom,kaanapali-videocc.h

## Purpose
Defines the device-tree binding constants for the Qualcomm kaanapali video clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for video codec clocks, power domains, and resets; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `VIDEO_CC` for video codec clocks, power domains, and resets.
- Macro inventory: 43 parsed numeric IDs with dominant prefixes `VIDEO_CC` (43).
- Section structure: `VIDEO_CC clocks`, `VIDEO_CC power domains`, `VIDEO_CC resets`.
- First exported IDs: `VIDEO_CC_AHB_CLK`=0, `VIDEO_CC_AHB_CLK_SRC`=1, `VIDEO_CC_MVS0_CLK`=2, `VIDEO_CC_MVS0_CLK_SRC`=3. Last exported IDs: `VIDEO_CC_MVS0C_BCR`=6, `VIDEO_CC_MVS0_FREERUN_CLK_ARES`=7, `VIDEO_CC_MVS0C_FREERUN_CLK_ARES`=8, `VIDEO_CC_XO_CLK_ARES`=9.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 10 sources/plls; 18 clocks; 5 power domains; 10 resets. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `VIDEO_CC_AHB_CLK_SRC`=1, `VIDEO_CC_MVS0_CLK_SRC`=3, `VIDEO_CC_MVS0A_CLK_SRC`=11; clocks: `VIDEO_CC_AHB_CLK`=0, `VIDEO_CC_MVS0_CLK`=2, `VIDEO_CC_MVS0_FREERUN_CLK`=4; power domains: `VIDEO_CC_MVS0A_GDSC`=0, `VIDEO_CC_MVS0_GDSC`=1, `VIDEO_CC_MVS0_VPP1_GDSC`=2; resets: `VIDEO_CC_INTERFACE_BCR`=0, `VIDEO_CC_MVS0_BCR`=1, `VIDEO_CC_MVS0_VPP0_BCR`=2.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_VIDEO_CC_KAANAPALI_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `VIDEO_CC clocks`, `VIDEO_CC power domains`, `VIDEO_CC resets`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the video clock controller and Venus/MVS codec consumers; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Reset IDs such as `VIDEO_CC_INTERFACE_BCR`=0, `VIDEO_CC_MVS0_BCR`=1 share the binding file with clock IDs and must be referenced through reset specifiers, not clock specifiers. Power-domain IDs such as `VIDEO_CC_MVS0A_GDSC`=0, `VIDEO_CC_MVS0_GDSC`=1 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Reset coverage should exercise deassert/assert paths for representative BCR/ARES IDs. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 43 numeric macros; numeric IDs span 0..27 in the exported macro lists.
