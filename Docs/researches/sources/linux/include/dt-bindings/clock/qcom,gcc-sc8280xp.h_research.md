# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-sc8280xp.h

## Purpose
Defines the device-tree binding constants for the Qualcomm sc8280xp global clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for SoC-wide peripheral clocks, resets, and GDSCs; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `GCC` for SoC-wide peripheral clocks, resets, and GDSCs.
- Macro inventory: 492 parsed numeric IDs with dominant prefixes `GCC` (468), `HLOS1` (8), `PCIE` (7), `USB30` (3), `UFS` (2).
- Section structure: `GCC clocks`, `GCC resets`, `GCC GDSCs`.
- First exported IDs: `GCC_GPLL0`=0, `GCC_GPLL0_OUT_EVEN`=1, `GCC_GPLL2`=2, `GCC_GPLL4`=3. Last exported IDs: `HLOS1_VOTE_TURING_MMU_TBU0_GDSC`=20, `HLOS1_VOTE_TURING_MMU_TBU1_GDSC`=21, `HLOS1_VOTE_TURING_MMU_TBU2_GDSC`=22, `HLOS1_VOTE_TURING_MMU_TBU3_GDSC`=23.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 127 sources/plls; 261 clocks; 24 power domains; 79 resets; 1 other ids. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `GCC_GPLL0`=0, `GCC_GPLL0_OUT_EVEN`=1, `GCC_GPLL2`=2; clocks: `GCC_AGGRE_NOC_PCIE0_TUNNEL_AXI_CLK`=7, `GCC_AGGRE_NOC_PCIE1_TUNNEL_AXI_CLK`=8, `GCC_AGGRE_NOC_PCIE_4_AXI_CLK`=9; power domains: `PCIE_0_TUNNEL_GDSC`=0, `PCIE_1_TUNNEL_GDSC`=1, `PCIE_2A_GDSC`=2; resets: `GCC_EMAC0_BCR`=0, `GCC_EMAC1_BCR`=1, `GCC_PCIE_0_LINK_DOWN_BCR`=2; other ids: `GCC_GPU_IREF_EN`=76.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_GCC_DIREWOLF_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `GCC clocks`, `GCC resets`, `GCC GDSCs`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the GCC provider and broad SoC consumers such as BLSP/QUP, USB, UFS, PCIe, SDCC, PDM, display, camera, video, GPU, and NoC interconnect blocks; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Reset IDs such as `GCC_EMAC0_BCR`=0, `GCC_EMAC1_BCR`=1 share the binding file with clock IDs and must be referenced through reset specifiers, not clock specifiers. Power-domain IDs such as `PCIE_0_TUNNEL_GDSC`=0, `PCIE_1_TUNNEL_GDSC`=1 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Reset coverage should exercise deassert/assert paths for representative BCR/ARES IDs. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 492 numeric macros; numeric IDs span 0..388 in the exported macro lists.
