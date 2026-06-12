# Research: sources/linux/include/dt-bindings/clock/qcom,ipq5210-gcc.h

## Purpose
Defines the device-tree binding constants for the Qualcomm ipq5210 global clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for SoC-wide peripheral clocks, resets, and GDSCs; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `GCC` for SoC-wide peripheral clocks, resets, and GDSCs.
- Macro inventory: 117 parsed numeric IDs with dominant prefixes `GCC` (112), `GPLL0` (2), `GPLL2` (2), `GPLL4` (1).
- Section structure: no explicit section comments.
- First exported IDs: `GCC_ADSS_PWM_CLK`=0, `GCC_ADSS_PWM_CLK_SRC`=1, `GCC_CMN_12GPLL_AHB_CLK`=2, `GCC_CMN_12GPLL_SYS_CLK`=3. Last exported IDs: `GPLL0`=113, `GPLL2_MAIN`=114, `GPLL2`=115, `GPLL4_MAIN`=116.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 45 sources/plls; 72 clocks. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `GCC_ADSS_PWM_CLK_SRC`=1, `GCC_CMN_12GPLL_AHB_CLK`=2, `GCC_CMN_12GPLL_SYS_CLK`=3; clocks: `GCC_ADSS_PWM_CLK`=0, `GCC_CNOC_LPASS_CFG_CLK`=4, `GCC_CNOC_PCIE0_1LANE_S_CLK`=5.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLOCK_IPQ_GCC_IPQ5210_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are the macro names themselves separate clocks, resets, and power-domain IDs.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the GCC provider and broad SoC consumers such as BLSP/QUP, USB, UFS, PCIe, SDCC, PDM, display, camera, video, GPU, and NoC interconnect blocks; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
The IDs appear as one contiguous-style namespace in the header; inserting new values in the middle would break ABI for existing device trees, so additions should append or use explicit reserved gaps.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. This header exports 117 numeric macros; numeric IDs span 0..116 in the exported macro lists.
