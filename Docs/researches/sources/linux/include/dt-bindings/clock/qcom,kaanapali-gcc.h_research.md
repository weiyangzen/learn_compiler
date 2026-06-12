# Research: sources/linux/include/dt-bindings/clock/qcom,kaanapali-gcc.h

## Purpose
Defines the device-tree binding constants for the Qualcomm kaanapali global clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for SoC-wide peripheral clocks, resets, and GDSCs; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `GCC` for SoC-wide peripheral clocks, resets, and GDSCs.
- Macro inventory: 226 parsed numeric IDs with dominant prefixes `GCC` (226).
- Section structure: `GCC clocks`, `GCC power domains`, `GCC resets`.
- First exported IDs: `GCC_AGGRE_NOC_PCIE_AXI_CLK`=0, `GCC_AGGRE_UFS_PHY_AXI_CLK`=1, `GCC_AGGRE_USB3_PRIM_AXI_CLK`=2, `GCC_BOOT_ROM_AHB_CLK`=3. Last exported IDs: `GCC_VIDEO_AXI0_CLK_ARES`=33, `GCC_VIDEO_AXI1_CLK_ARES`=34, `GCC_VIDEO_BCR`=35, `GCC_VIDEO_XO_CLK_ARES`=36.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 61 sources/plls; 122 clocks; 6 power domains; 37 resets. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `GCC_GP1_CLK_SRC`=21, `GCC_GP2_CLK_SRC`=23, `GCC_GP3_CLK_SRC`=25; clocks: `GCC_AGGRE_NOC_PCIE_AXI_CLK`=0, `GCC_AGGRE_UFS_PHY_AXI_CLK`=1, `GCC_AGGRE_USB3_PRIM_AXI_CLK`=2; power domains: `GCC_PCIE_0_GDSC`=0, `GCC_PCIE_0_PHY_GDSC`=1, `GCC_UFS_MEM_PHY_GDSC`=2; resets: `GCC_CAMERA_BCR`=0, `GCC_DISPLAY_BCR`=1, `GCC_EVA_AXI0_CLK_ARES`=2.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_GCC_KAANAPALI_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `GCC clocks`, `GCC power domains`, `GCC resets`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the GCC provider and broad SoC consumers such as BLSP/QUP, USB, UFS, PCIe, SDCC, PDM, display, camera, video, GPU, and NoC interconnect blocks; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Reset IDs such as `GCC_CAMERA_BCR`=0, `GCC_DISPLAY_BCR`=1 share the binding file with clock IDs and must be referenced through reset specifiers, not clock specifiers. Power-domain IDs such as `GCC_PCIE_0_GDSC`=0, `GCC_PCIE_0_PHY_GDSC`=1 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Reset coverage should exercise deassert/assert paths for representative BCR/ARES IDs. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 226 numeric macros; numeric IDs span 0..182 in the exported macro lists.
