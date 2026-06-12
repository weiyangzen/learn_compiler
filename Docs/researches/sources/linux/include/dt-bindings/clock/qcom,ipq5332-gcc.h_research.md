# Research: sources/linux/include/dt-bindings/clock/qcom,ipq5332-gcc.h

## Purpose
Defines the device-tree binding constants for the Qualcomm ipq5332 global clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for SoC-wide peripheral clocks, resets, and GDSCs; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `GCC` for SoC-wide peripheral clocks, resets, and GDSCs.
- Macro inventory: 326 parsed numeric IDs with dominant prefixes `GCC` (320), `GPLL0` (2), `GPLL2` (2), `GPLL4` (2).
- Section structure: no explicit section comments.
- First exported IDs: `GPLL0_MAIN`=0, `GPLL0`=1, `GPLL2_MAIN`=2, `GPLL2`=3. Last exported IDs: `GCC_IM_SLEEP_CLK_ARES`=169, `GCC_NSSNOC_PCNOC_1_CLK_ARES`=170, `GCC_UNIPHY0_XPCS_ARES`=171, `GCC_UNIPHY1_XPCS_ARES`=172.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 51 sources/plls; 102 clocks; 173 resets. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `GPLL0_MAIN`=0, `GPLL0`=1, `GPLL2_MAIN`=2; clocks: `GCC_ADSS_PWM_CLK`=6, `GCC_AHB_CLK`=8, `GCC_BLSP1_AHB_CLK`=10; resets: `GCC_ADSS_BCR`=0, `GCC_ADSS_PWM_CLK_ARES`=1, `GCC_AHB_CLK_ARES`=2.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_GCC_IPQ5332_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are the macro names themselves separate clocks, resets, and power-domain IDs.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the GCC provider and broad SoC consumers such as BLSP/QUP, USB, UFS, PCIe, SDCC, PDM, display, camera, video, GPU, and NoC interconnect blocks; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Reset IDs such as `GCC_ADSS_BCR`=0, `GCC_ADSS_PWM_CLK_ARES`=1 share the binding file with clock IDs and must be referenced through reset specifiers, not clock specifiers.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Reset coverage should exercise deassert/assert paths for representative BCR/ARES IDs. This header exports 326 numeric macros; numeric IDs span 0..172 in the exported macro lists.
