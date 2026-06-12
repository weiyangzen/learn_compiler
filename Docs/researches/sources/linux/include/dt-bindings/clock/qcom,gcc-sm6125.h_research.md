# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-sm6125.h

## Purpose
Defines the device-tree binding constants for the Qualcomm sm6125 global clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for SoC-wide peripheral clocks, resets, and GDSCs; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `GCC` for SoC-wide peripheral clocks, resets, and GDSCs.
- Macro inventory: 227 parsed numeric IDs with dominant prefixes `GCC` (203), `HLOS1` (4), `GPLL0` (3), `CAMSS` (3), `GPLL6` (2).
- Section structure: `GDSCs`.
- First exported IDs: `GPLL0_OUT_AUX2`=0, `GPLL0_OUT_MAIN`=1, `GPLL6_OUT_MAIN`=2, `GPLL7_OUT_MAIN`=3. Last exported IDs: `GCC_USB_PHY_CFG_AHB2PHY_BCR`=4, `GCC_USB3_PHY_PRIM_SP0_BCR`=5, `GCC_USB3PHY_PHY_PRIM_SP0_BCR`=6, `GCC_CAMSS_MICRO_BCR`=7.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 65 sources/plls; 144 clocks; 10 power domains; 8 resets. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `GPLL0_OUT_AUX2`=0, `GPLL0_OUT_MAIN`=1, `GPLL6_OUT_MAIN`=2; clocks: `GCC_AHB2PHY_CSI_CLK`=14, `GCC_AHB2PHY_USB_CLK`=15, `GCC_APC_VS_CLK`=16; power domains: `USB30_PRIM_GDSC`=0, `UFS_PHY_GDSC`=1, `CAMSS_VFE0_GDSC`=2; resets: `GCC_QUSB2PHY_PRIM_BCR`=0, `GCC_QUSB2PHY_SEC_BCR`=1, `GCC_UFS_PHY_BCR`=2.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_GCC_SM6125_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `GDSCs`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the GCC provider and broad SoC consumers such as BLSP/QUP, USB, UFS, PCIe, SDCC, PDM, display, camera, video, GPU, and NoC interconnect blocks; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Reset IDs such as `GCC_QUSB2PHY_PRIM_BCR`=0, `GCC_QUSB2PHY_SEC_BCR`=1 share the binding file with clock IDs and must be referenced through reset specifiers, not clock specifiers. Power-domain IDs such as `USB30_PRIM_GDSC`=0, `UFS_PHY_GDSC`=1 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Reset coverage should exercise deassert/assert paths for representative BCR/ARES IDs. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 227 numeric macros; numeric IDs span 0..208 in the exported macro lists.
