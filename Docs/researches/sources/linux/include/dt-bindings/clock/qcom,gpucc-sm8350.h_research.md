# Research: sources/linux/include/dt-bindings/clock/qcom,gpucc-sm8350.h

## Purpose
Defines the device-tree binding constants for the Qualcomm sm8350 GPU clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for GPU core, GMU, CX/GX domains, and graphics resets; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `GPU_CC` for GPU core, GMU, CX/GX domains, and graphics resets.
- Macro inventory: 37 parsed numeric IDs with dominant prefixes `GPU_CC` (27), `GPUCC` (8), `GPU_CX` (1), `GPU_GX` (1).
- Section structure: `GPU_CC clocks`, `GPU_CC resets`, `GPU_CC GDSCRs`.
- First exported IDs: `GPU_CC_AHB_CLK`=0, `GPU_CC_CB_CLK`=1, `GPU_CC_CRC_AHB_CLK`=2, `GPU_CC_CX_APB_CLK`=3. Last exported IDs: `GPUCC_GPU_CC_GX_BCR`=6, `GPUCC_GPU_CC_XO_BCR`=7, `GPU_CX_GDSC`=0, `GPU_GX_GDSC`=1.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 6 sources/plls; 21 clocks; 2 power domains; 8 resets. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `GPU_CC_GMU_CLK_SRC`=12, `GPU_CC_HUB_AHB_DIV_CLK_SRC`=17, `GPU_CC_HUB_CLK_SRC`=19; clocks: `GPU_CC_AHB_CLK`=0, `GPU_CC_CB_CLK`=1, `GPU_CC_CRC_AHB_CLK`=2; power domains: `GPU_CX_GDSC`=0, `GPU_GX_GDSC`=1; resets: `GPUCC_GPU_CC_ACD_BCR`=0, `GPUCC_GPU_CC_CB_BCR`=1, `GPUCC_GPU_CC_CX_BCR`=2.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_GPU_CC_SM8350_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `GPU_CC clocks`, `GPU_CC resets`, `GPU_CC GDSCRs`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the GPUCC/GX clock providers plus Adreno/GMU, GPU SMMU, and graphics power-domain consumers; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Reset IDs such as `GPUCC_GPU_CC_ACD_BCR`=0, `GPUCC_GPU_CC_CB_BCR`=1 share the binding file with clock IDs and must be referenced through reset specifiers, not clock specifiers. Power-domain IDs such as `GPU_CX_GDSC`=0, `GPU_GX_GDSC`=1 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Reset coverage should exercise deassert/assert paths for representative BCR/ARES IDs. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 37 numeric macros; numeric IDs span 0..26 in the exported macro lists.
