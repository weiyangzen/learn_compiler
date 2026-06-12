# Research: sources/linux/include/dt-bindings/clock/qcom,lpasscorecc-sc7180.h

## Purpose
Defines the device-tree binding constants for the Qualcomm sc7180 LPASS core clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for LPASS core clocks and power domains; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `LPASS_CORE_CC` for LPASS core clocks and power domains.
- Macro inventory: 14 parsed numeric IDs with dominant prefixes `LPASS_AUDIO` (6), `LPASS_LPAAUDIO` (2), `LPAIF` (2), `CORE` (1), `EXT` (1).
- Section structure: `LPASS_CORE_CC clocks`, `LPASS Core power domains`, `LPASS Audio power domains`.
- First exported IDs: `LPASS_LPAAUDIO_DIG_PLL`=0, `LPASS_LPAAUDIO_DIG_PLL_OUT_ODD`=1, `CORE_CLK_SRC`=2, `EXT_MCLK0_CLK_SRC`=3. Last exported IDs: `LPASS_AUDIO_CORE_SYSNOC_MPORT_CORE_CLK`=10, `LPASS_CORE_HM_GDSCR`=0, `LPASS_AUDIO_HM_GDSCR`=0, `LPASS_PDC_HM_GDSCR`=1.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 6 sources/plls; 5 clocks; 3 power domains. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `LPASS_LPAAUDIO_DIG_PLL`=0, `LPASS_LPAAUDIO_DIG_PLL_OUT_ODD`=1, `CORE_CLK_SRC`=2; clocks: `LPASS_AUDIO_CORE_CORE_CLK`=6, `LPASS_AUDIO_CORE_EXT_MCLK0_CLK`=7, `LPASS_AUDIO_CORE_LPAIF_PRI_IBIT_CLK`=8; power domains: `LPASS_CORE_HM_GDSCR`=0, `LPASS_AUDIO_HM_GDSCR`=0, `LPASS_PDC_HM_GDSCR`=1.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_LPASS_CORE_CC_SC7180_H` prevents multiple inclusion, and /* SPDX-License-Identifier: GPL-2.0-only */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `LPASS_CORE_CC clocks`, `LPASS Core power domains`, `LPASS Audio power domains`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the LPASS/LCC audio clock providers, QDSP6, MI2S/PCM/SPDIF, SoundWire, and audio power-domain consumers; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Power-domain IDs such as `LPASS_CORE_HM_GDSCR`=0, `LPASS_AUDIO_HM_GDSCR`=0 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 14 numeric macros; numeric IDs span 0..10 in the exported macro lists.
