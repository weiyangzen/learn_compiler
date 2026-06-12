# Research: sources/linux/include/dt-bindings/clock/qcom,lpassaudiocc-sc7280.h

## Purpose
Defines the device-tree binding constants for the Qualcomm sc7280 LPASS audio clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for audio PLL, RX/TX/SWA clocks, CSR muxes, AON clocks, and audio GDSCs; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `LPASS_AUDIO_CC / LPASS_AON_CC` for audio PLL, RX/TX/SWA clocks, CSR muxes, AON clocks, and audio GDSCs.
- Macro inventory: 31 parsed numeric IDs with dominant prefixes `LPASS_AUDIO` (19), `LPASS_AON` (12).
- Section structure: `LPASS_AUDIO_CC clocks`, `LPASS AUDIO CC CSR`, `LPASS_AON_CC clocks`, `LPASS_AON_CC power domains`.
- First exported IDs: `LPASS_AUDIO_CC_PLL`=0, `LPASS_AUDIO_CC_PLL_OUT_AUX2`=1, `LPASS_AUDIO_CC_PLL_OUT_AUX2_DIV_CLK_SRC`=2, `LPASS_AUDIO_CC_PLL_OUT_MAIN_DIV_CLK_SRC`=3. Last exported IDs: `LPASS_AON_CC_TX_MCLK_CLK`=8, `LPASS_AON_CC_TX_MCLK_RCG_CLK_SRC`=9, `LPASS_AON_CC_VA_MEM0_CLK`=10, `LPASS_AON_CC_LPASS_AUDIO_HM_GDSC`=0.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 15 sources/plls; 12 clocks; 1 power domains; 3 other ids. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `LPASS_AUDIO_CC_PLL`=0, `LPASS_AUDIO_CC_PLL_OUT_AUX2`=1, `LPASS_AUDIO_CC_PLL_OUT_AUX2_DIV_CLK_SRC`=2; clocks: `LPASS_AUDIO_CC_CODEC_MEM0_CLK`=5, `LPASS_AUDIO_CC_CODEC_MEM1_CLK`=6, `LPASS_AUDIO_CC_CODEC_MEM2_CLK`=7; power domains: `LPASS_AON_CC_LPASS_AUDIO_HM_GDSC`=0; other ids: `LPASS_AUDIO_SWR_RX_CGCR`=0, `LPASS_AUDIO_SWR_TX_CGCR`=1, `LPASS_AUDIO_SWR_WSA_CGCR`=2.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_LPASS_AUDIO_CC_SC7280_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `LPASS_AUDIO_CC clocks`, `LPASS AUDIO CC CSR`, `LPASS_AON_CC clocks`, `LPASS_AON_CC power domains`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the LPASS/LCC audio clock providers, QDSP6, MI2S/PCM/SPDIF, SoundWire, and audio power-domain consumers; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Power-domain IDs such as `LPASS_AON_CC_LPASS_AUDIO_HM_GDSC`=0 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 31 numeric macros; numeric IDs span 0..15 in the exported macro lists.
