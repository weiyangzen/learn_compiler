# Research: sources/linux/include/dt-bindings/clock/qcom,glymur-tcsr.h

## Purpose
Defines the device-tree binding constants for the Qualcomm glymur TCSR clock-reference binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for reference-clock enable lines for PCIe, USB, eDP, and UFS; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `TCSR_CC` for reference-clock enable lines for PCIe, USB, eDP, and UFS.
- Macro inventory: 13 parsed numeric IDs with dominant prefixes `TCSR_PCIE` (4), `TCSR_USB2` (4), `TCSR_USB3` (2), `TCSR_USB4` (2), `TCSR_EDP` (1).
- Section structure: `TCSR_CC clocks`.
- First exported IDs: `TCSR_EDP_CLKREF_EN`=0, `TCSR_PCIE_1_CLKREF_EN`=1, `TCSR_PCIE_2_CLKREF_EN`=2, `TCSR_PCIE_3_CLKREF_EN`=3. Last exported IDs: `TCSR_USB3_0_CLKREF_EN`=9, `TCSR_USB3_1_CLKREF_EN`=10, `TCSR_USB4_1_CLKREF_EN`=11, `TCSR_USB4_2_CLKREF_EN`=12.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 13 clocks. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are clocks: `TCSR_EDP_CLKREF_EN`=0, `TCSR_PCIE_1_CLKREF_EN`=1, `TCSR_PCIE_2_CLKREF_EN`=2.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_TCSR_CC_GLYMUR_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `TCSR_CC clocks`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the TCSR reference-clock provider and high-speed PHY consumers; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
The IDs appear as one contiguous-style namespace in the header; inserting new values in the middle would break ABI for existing device trees, so additions should append or use explicit reserved gaps.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. This header exports 13 numeric macros; numeric IDs span 0..12 in the exported macro lists.
