# Research: sources/linux/include/dt-bindings/clock/qcom,glymur-gcc.h

## Purpose
Defines the device-tree binding constants for the Qualcomm glymur global clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for SoC-wide peripheral clocks, resets, and GDSCs; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `GCC` for SoC-wide peripheral clocks, resets, and GDSCs.
- Macro inventory: 564 parsed numeric IDs with dominant prefixes `GCC` (564).
- Section structure: `GCC clocks`, `GCC power domains`, `GCC resets`.
- First exported IDs: `GCC_GPLL0`=0, `GCC_GPLL0_OUT_EVEN`=1, `GCC_GPLL1`=2, `GCC_GPLL14`=3. Last exported IDs: `GCC_VIDEO_AXI0_CLK_ARES`=89, `GCC_VIDEO_AXI1_CLK_ARES`=90, `GCC_VIDEO_BCR`=91, `GCC_VIDEO_AXI0C_CLK_ARES`=92.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 168 sources/plls; 276 clocks; 27 power domains; 93 resets. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `GCC_GPLL0`=0, `GCC_GPLL0_OUT_EVEN`=1, `GCC_GPLL1`=2; clocks: `GCC_AGGRE_NOC_PCIE_3A_WEST_SF_AXI_CLK`=10, `GCC_AGGRE_NOC_PCIE_3B_WEST_SF_AXI_CLK`=11, `GCC_AGGRE_NOC_PCIE_4_WEST_SF_AXI_CLK`=12; power domains: `GCC_PCIE_0_TUNNEL_GDSC`=0, `GCC_PCIE_1_TUNNEL_GDSC`=1, `GCC_PCIE_2_TUNNEL_GDSC`=2; resets: `GCC_AV1E_BCR`=0, `GCC_CAMERA_BCR`=1, `GCC_DISPLAY_BCR`=2.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_GCC_GLYMUR_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `GCC clocks`, `GCC power domains`, `GCC resets`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the GCC provider and broad SoC consumers such as BLSP/QUP, USB, UFS, PCIe, SDCC, PDM, display, camera, video, GPU, and NoC interconnect blocks; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Reset IDs such as `GCC_AV1E_BCR`=0, `GCC_CAMERA_BCR`=1 share the binding file with clock IDs and must be referenced through reset specifiers, not clock specifiers. Power-domain IDs such as `GCC_PCIE_0_TUNNEL_GDSC`=0, `GCC_PCIE_1_TUNNEL_GDSC`=1 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Reset coverage should exercise deassert/assert paths for representative BCR/ARES IDs. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 564 numeric macros; numeric IDs span 0..443 in the exported macro lists.
