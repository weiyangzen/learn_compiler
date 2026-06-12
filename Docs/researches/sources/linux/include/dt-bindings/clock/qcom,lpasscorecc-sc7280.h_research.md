# Research: sources/linux/include/dt-bindings/clock/qcom,lpasscorecc-sc7280.h

## Purpose
Defines the device-tree binding constants for the Qualcomm sc7280 LPASS core clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for LPASS core clocks and power domains; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `LPASS_CORE_CC` for LPASS core clocks and power domains.
- Macro inventory: 15 parsed numeric IDs with dominant prefixes `LPASS_CORE` (15).
- Section structure: `LPASS_CORE_CC clocks`, `LPASS_CORE_CC power domains`.
- First exported IDs: `LPASS_CORE_CC_DIG_PLL`=0, `LPASS_CORE_CC_DIG_PLL_OUT_MAIN_DIV_CLK_SRC`=1, `LPASS_CORE_CC_DIG_PLL_OUT_ODD`=2, `LPASS_CORE_CC_CORE_CLK`=3. Last exported IDs: `LPASS_CORE_CC_SYSNOC_MPORT_CORE_CLK`=11, `LPASS_CORE_CC_EXT_MCLK0_CLK`=12, `LPASS_CORE_CC_EXT_MCLK0_CLK_SRC`=13, `LPASS_CORE_CC_LPASS_CORE_HM_GDSC`=0.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 7 sources/plls; 7 clocks; 1 power domains. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `LPASS_CORE_CC_DIG_PLL`=0, `LPASS_CORE_CC_DIG_PLL_OUT_MAIN_DIV_CLK_SRC`=1, `LPASS_CORE_CC_DIG_PLL_OUT_ODD`=2; clocks: `LPASS_CORE_CC_CORE_CLK`=3, `LPASS_CORE_CC_EXT_IF0_IBIT_CLK`=6, `LPASS_CORE_CC_EXT_IF1_IBIT_CLK`=8; power domains: `LPASS_CORE_CC_LPASS_CORE_HM_GDSC`=0.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_LPASS_CORE_CC_SC7280_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `LPASS_CORE_CC clocks`, `LPASS_CORE_CC power domains`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the LPASS/LCC audio clock providers, QDSP6, MI2S/PCM/SPDIF, SoundWire, and audio power-domain consumers; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Power-domain IDs such as `LPASS_CORE_CC_LPASS_CORE_HM_GDSC`=0 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 15 numeric macros; numeric IDs span 0..13 in the exported macro lists.
