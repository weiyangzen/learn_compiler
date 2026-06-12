# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-qcm2290.h

## Purpose
Defines the device-tree binding constants for the Qualcomm qcm2290 global clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for SoC-wide peripheral clocks, resets, and GDSCs; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `GCC` for SoC-wide peripheral clocks, resets, and GDSCs.
- Macro inventory: 173 parsed numeric IDs with dominant prefixes `GCC` (153), `HLOS1` (4), `GPLL0` (2), `GPLL3` (2), `GPLL6` (2).
- Section structure: `GCC clocks`, `GCC resets`, `Indexes for GDSCs`.
- First exported IDs: `GPLL0`=0, `GPLL0_OUT_AUX2`=1, `GPLL1`=2, `GPLL10`=3. Last exported IDs: `HLOS1_VOTE_TURING_MMU_TBU1_GDSC`=4, `HLOS1_VOTE_TURING_MMU_TBU0_GDSC`=5, `HLOS1_VOTE_MM_SNOC_MMU_TBU_RT_GDSC`=6, `HLOS1_VOTE_MM_SNOC_MMU_TBU_NRT_GDSC`=7.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 55 sources/plls; 92 clocks; 8 power domains; 17 resets; 1 other ids. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `GPLL0`=0, `GPLL0_OUT_AUX2`=1, `GPLL1`=2; clocks: `GCC_AHB2PHY_CSI_CLK`=16, `GCC_AHB2PHY_USB_CLK`=17, `GCC_APC_VS_CLK`=18; power domains: `GCC_CAMSS_TOP_GDSC`=0, `GCC_USB30_PRIM_GDSC`=1, `GCC_VCODEC0_GDSC`=2; resets: `GCC_CAMSS_OPE_BCR`=0, `GCC_CAMSS_TFE_BCR`=1, `GCC_CAMSS_TOP_BCR`=2; other ids: `GCC_USB30_PRIM_MOCK_UTMI_POSTDIV`=132.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_GCC_QCM2290_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `GCC clocks`, `GCC resets`, `Indexes for GDSCs`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the GCC provider and broad SoC consumers such as BLSP/QUP, USB, UFS, PCIe, SDCC, PDM, display, camera, video, GPU, and NoC interconnect blocks; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Reset IDs such as `GCC_CAMSS_OPE_BCR`=0, `GCC_CAMSS_TFE_BCR`=1 share the binding file with clock IDs and must be referenced through reset specifiers, not clock specifiers. Power-domain IDs such as `GCC_CAMSS_TOP_GDSC`=0, `GCC_USB30_PRIM_GDSC`=1 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Reset coverage should exercise deassert/assert paths for representative BCR/ARES IDs. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 173 numeric macros; numeric IDs span 0..147 in the exported macro lists.
