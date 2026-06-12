# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-sm8350.h

## Purpose
Defines the device-tree binding constants for the Qualcomm sm8350 global clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for SoC-wide peripheral clocks, resets, and GDSCs; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `GCC` for SoC-wide peripheral clocks, resets, and GDSCs.
- Macro inventory: 247 parsed numeric IDs with dominant prefixes `GCC` (227), `UFS` (8), `PCIE` (4), `HLOS1` (4), `USB3` (2).
- Section structure: `GCC HW clocks`, `GCC clocks`, `GCC resets`, `GCC power domains`.
- First exported IDs: `PCIE_0_PIPE_CLK`=1, `PCIE_1_PIPE_CLK`=2, `UFS_CARD_RX_SYMBOL_0_CLK`=3, `UFS_CARD_RX_SYMBOL_1_CLK`=4. Last exported IDs: `HLOS1_VOTE_MMNOC_MMU_TBU_HF0_GDSC`=6, `HLOS1_VOTE_MMNOC_MMU_TBU_HF1_GDSC`=7, `HLOS1_VOTE_MMNOC_MMU_TBU_SF0_GDSC`=8, `HLOS1_VOTE_MMNOC_MMU_TBU_SF1_GDSC`=9.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 62 sources/plls; 136 clocks; 10 power domains; 38 resets; 1 other ids. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `GCC_GP1_CLK_SRC`=30, `GCC_GP2_CLK_SRC`=32, `GCC_GP3_CLK_SRC`=34; clocks: `PCIE_0_PIPE_CLK`=1, `PCIE_1_PIPE_CLK`=2, `UFS_CARD_RX_SYMBOL_0_CLK`=3; power domains: `PCIE_0_GDSC`=0, `PCIE_1_GDSC`=1, `UFS_CARD_GDSC`=2; resets: `GCC_CAMERA_BCR`=0, `GCC_DISPLAY_BCR`=1, `GCC_GPU_BCR`=2; other ids: `GCC_GPU_IREF_EN`=41.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_GCC_SM8350_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `GCC HW clocks`, `GCC clocks`, `GCC resets`, `GCC power domains`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the GCC provider and broad SoC consumers such as BLSP/QUP, USB, UFS, PCIe, SDCC, PDM, display, camera, video, GPU, and NoC interconnect blocks; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Reset IDs such as `GCC_CAMERA_BCR`=0, `GCC_DISPLAY_BCR`=1 share the binding file with clock IDs and must be referenced through reset specifiers, not clock specifiers. Power-domain IDs such as `PCIE_0_GDSC`=0, `PCIE_1_GDSC`=1 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Reset coverage should exercise deassert/assert paths for representative BCR/ARES IDs. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 247 numeric macros; numeric IDs span 0..199 in the exported macro lists.
