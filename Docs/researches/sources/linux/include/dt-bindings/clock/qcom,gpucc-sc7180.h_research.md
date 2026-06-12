# Research: sources/linux/include/dt-bindings/clock/qcom,gpucc-sc7180.h

## Purpose
Defines the device-tree binding constants for the Qualcomm sc7180 GPU clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for GPU core, GMU, CX/GX domains, and graphics resets; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `GPU_CC` for GPU core, GMU, CX/GX domains, and graphics resets.
- Macro inventory: 10 parsed numeric IDs with dominant prefixes `GPU_CC` (8), `CX` (1), `GX_GDSC` (1).
- Section structure: `GPU_CC GDSCRs`.
- First exported IDs: `GPU_CC_PLL1`=0, `GPU_CC_AHB_CLK`=1, `GPU_CC_CRC_AHB_CLK`=2, `GPU_CC_CX_GMU_CLK`=3. Last exported IDs: `GPU_CC_CXO_CLK`=6, `GPU_CC_GMU_CLK_SRC`=7, `CX_GDSC`=0, `GX_GDSC`=1.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 2 sources/plls; 6 clocks; 2 power domains. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `GPU_CC_PLL1`=0, `GPU_CC_GMU_CLK_SRC`=7; clocks: `GPU_CC_AHB_CLK`=1, `GPU_CC_CRC_AHB_CLK`=2, `GPU_CC_CX_GMU_CLK`=3; power domains: `CX_GDSC`=0, `GX_GDSC`=1.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_GPU_CC_SC7180_H` prevents multiple inclusion, and /* SPDX-License-Identifier: GPL-2.0-only */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `GPU_CC GDSCRs`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the GPUCC/GX clock providers plus Adreno/GMU, GPU SMMU, and graphics power-domain consumers; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Power-domain IDs such as `CX_GDSC`=0, `GX_GDSC`=1 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 10 numeric macros; numeric IDs span 0..7 in the exported macro lists.
