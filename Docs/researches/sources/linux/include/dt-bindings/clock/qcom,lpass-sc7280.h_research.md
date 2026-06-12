# Research: sources/linux/include/dt-bindings/clock/qcom,lpass-sc7280.h

## Purpose
Defines the device-tree binding constants for the Qualcomm sc7280 LPASS top-level clock binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for QDSP6/Q6SS and LPASS top clocks; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `LPASS` for QDSP6/Q6SS and LPASS top clocks.
- Macro inventory: 6 parsed numeric IDs with dominant prefixes `LPASS_QDSP6SS` (3), `LPASS_Q6SS` (2), `LPASS_TOP` (1).
- Section structure: no explicit section comments.
- First exported IDs: `LPASS_Q6SS_AHBM_CLK`=0, `LPASS_Q6SS_AHBS_CLK`=1, `LPASS_TOP_CC_LPI_Q6_AXIM_HS_CLK`=2, `LPASS_QDSP6SS_XO_CLK`=3. Last exported IDs: `LPASS_TOP_CC_LPI_Q6_AXIM_HS_CLK`=2, `LPASS_QDSP6SS_XO_CLK`=3, `LPASS_QDSP6SS_SLEEP_CLK`=4, `LPASS_QDSP6SS_CORE_CLK`=5.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 6 clocks. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are clocks: `LPASS_Q6SS_AHBM_CLK`=0, `LPASS_Q6SS_AHBS_CLK`=1, `LPASS_TOP_CC_LPI_Q6_AXIM_HS_CLK`=2.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_LPASS_SC7280_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are the macro names themselves separate clocks, resets, and power-domain IDs.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the LPASS/LCC audio clock providers, QDSP6, MI2S/PCM/SPDIF, SoundWire, and audio power-domain consumers; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
The IDs appear as one contiguous-style namespace in the header; inserting new values in the middle would break ABI for existing device trees, so additions should append or use explicit reserved gaps.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. This header exports 6 numeric macros; numeric IDs span 0..5 in the exported macro lists.
