# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-sm8150.h

## Purpose
Defines the device-tree binding constants for the Qualcomm sm8150 global clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for SoC-wide peripheral clocks, resets, and GDSCs; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `GCC` for SoC-wide peripheral clocks, resets, and GDSCs.
- Macro inventory: 240 parsed numeric IDs with dominant prefixes `GCC` (229), `GPLL0` (2), `PCIE` (2), `UFS` (2), `USB30` (2).
- Section structure: `GCC clocks`, `Reset clocks`, `GCC GDSCRs`.
- First exported IDs: `GCC_AGGRE_NOC_PCIE_TBU_CLK`=0, `GCC_AGGRE_UFS_CARD_AXI_CLK`=1, `GCC_AGGRE_UFS_CARD_AXI_HW_CTL_CLK`=2, `GCC_AGGRE_UFS_PHY_AXI_CLK`=3. Last exported IDs: `UFS_PHY_GDSC`=3, `USB30_PRIM_GDSC`=4, `USB30_SEC_GDSC`=5, `EMAC_GDSC`=6.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 56 sources/plls; 145 clocks; 7 power domains; 32 resets. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `GCC_CPUSS_AHB_CLK_SRC`=15, `GCC_EMAC_PTP_CLK_SRC`=26, `GCC_EMAC_RGMII_CLK_SRC`=28; clocks: `GCC_AGGRE_NOC_PCIE_TBU_CLK`=0, `GCC_AGGRE_UFS_CARD_AXI_CLK`=1, `GCC_AGGRE_UFS_CARD_AXI_HW_CTL_CLK`=2; power domains: `PCIE_0_GDSC`=0, `PCIE_1_GDSC`=1, `UFS_CARD_GDSC`=2; resets: `GCC_EMAC_BCR`=0, `GCC_GPU_BCR`=1, `GCC_MMSS_BCR`=2.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_GCC_SM8150_H` prevents multiple inclusion, and /* SPDX-License-Identifier: GPL-2.0 */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `GCC clocks`, `Reset clocks`, `GCC GDSCRs`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the GCC provider and broad SoC consumers such as BLSP/QUP, USB, UFS, PCIe, SDCC, PDM, display, camera, video, GPU, and NoC interconnect blocks; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Reset IDs such as `GCC_EMAC_BCR`=0, `GCC_GPU_BCR`=1 share the binding file with clock IDs and must be referenced through reset specifiers, not clock specifiers. Power-domain IDs such as `PCIE_0_GDSC`=0, `PCIE_1_GDSC`=1 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Reset coverage should exercise deassert/assert paths for representative BCR/ARES IDs. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 240 numeric macros; numeric IDs span 0..200 in the exported macro lists.
