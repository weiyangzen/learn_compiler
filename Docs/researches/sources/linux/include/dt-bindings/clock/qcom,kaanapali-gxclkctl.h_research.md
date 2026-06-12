# Research: sources/linux/include/dt-bindings/clock/qcom,kaanapali-gxclkctl.h

## Purpose
Defines the device-tree binding constants for the Qualcomm kaanapali graphics GX clock-control binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for GX graphics power domains; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `GX_CLKCTL` for GX graphics power domains.
- Macro inventory: 2 parsed numeric IDs with dominant prefixes `GX_CLKCTL` (2).
- Section structure: `GX_CLKCTL power domains`.
- First exported IDs: `GX_CLKCTL_GX_GDSC`=0, `GX_CLKCTL_GX_SLICE_GDSC`=1. Last exported IDs: `GX_CLKCTL_GX_GDSC`=0, `GX_CLKCTL_GX_SLICE_GDSC`=1.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 2 power domains. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are power domains: `GX_CLKCTL_GX_GDSC`=0, `GX_CLKCTL_GX_SLICE_GDSC`=1.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_GX_CLKCTL_KAANAPALI_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `GX_CLKCTL power domains`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the GPUCC/GX clock providers plus Adreno/GMU, GPU SMMU, and graphics power-domain consumers; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
The IDs appear as one contiguous-style namespace in the header; inserting new values in the middle would break ABI for existing device trees, so additions should append or use explicit reserved gaps. Power-domain IDs such as `GX_CLKCTL_GX_GDSC`=0, `GX_CLKCTL_GX_SLICE_GDSC`=1 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 2 numeric macros; numeric IDs span 0..1 in the exported macro lists.
