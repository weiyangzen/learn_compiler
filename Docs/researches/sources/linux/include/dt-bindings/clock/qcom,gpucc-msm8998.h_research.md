# Research: sources/linux/include/dt-bindings/clock/qcom,gpucc-msm8998.h

## Purpose
Defines the device-tree binding constants for the Qualcomm msm8998 GPU clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for GPU core, GMU, CX/GX domains, and graphics resets; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `GPU_CC` for GPU core, GMU, CX/GX domains, and graphics resets.
- Macro inventory: 17 parsed numeric IDs with dominant prefixes `GFX3D` (4), `RBCPR` (3), `GPUPLL0` (2), `RBBMTIMER` (2), `GPU_CX` (2).
- Section structure: no explicit section comments.
- First exported IDs: `GPUPLL0`=0, `GPUPLL0_OUT_EVEN`=1, `RBCPR_CLK_SRC`=2, `GFX3D_CLK_SRC`=3. Last exported IDs: `GPU_GX_BCR`=2, `GPU_ISENSE_BCR`=3, `GPU_CX_GDSC`=1, `GPU_GX_GDSC`=2.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 6 sources/plls; 5 clocks; 2 power domains; 4 resets. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `GPUPLL0`=0, `GPUPLL0_OUT_EVEN`=1, `RBCPR_CLK_SRC`=2; clocks: `RBCPR_CLK`=6, `GFX3D_CLK`=7, `RBBMTIMER_CLK`=8; power domains: `GPU_CX_GDSC`=1, `GPU_GX_GDSC`=2; resets: `GPU_CX_BCR`=0, `RBCPR_BCR`=1, `GPU_GX_BCR`=2.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_MSM_GPUCC_8998_H` prevents multiple inclusion, and /* SPDX-License-Identifier: GPL-2.0 */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are the macro names themselves separate clocks, resets, and power-domain IDs.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the GPUCC/GX clock providers plus Adreno/GMU, GPU SMMU, and graphics power-domain consumers; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Reset IDs such as `GPU_CX_BCR`=0, `RBCPR_BCR`=1 share the binding file with clock IDs and must be referenced through reset specifiers, not clock specifiers. Power-domain IDs such as `GPU_CX_GDSC`=1, `GPU_GX_GDSC`=2 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Reset coverage should exercise deassert/assert paths for representative BCR/ARES IDs. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 17 numeric macros; numeric IDs span 0..10 in the exported macro lists.
