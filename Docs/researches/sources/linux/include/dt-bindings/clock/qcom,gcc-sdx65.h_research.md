# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-sdx65.h

## Purpose
Defines the device-tree binding constants for the Qualcomm sdx65 global clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for SoC-wide peripheral clocks, resets, and GDSCs; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `GCC` for SoC-wide peripheral clocks, resets, and GDSCs.
- Macro inventory: 107 parsed numeric IDs with dominant prefixes `GCC` (103), `GPLL0` (2), `USB30` (1), `PCIE` (1).
- Section structure: `GCC clocks`, `GCC resets`, `GCC power domains`.
- First exported IDs: `GPLL0`=0, `GPLL0_OUT_EVEN`=1, `GCC_AHB_PCIE_LINK_CLK`=2, `GCC_BLSP1_AHB_CLK`=3. Last exported IDs: `GCC_USB3PHY_PHY_BCR`=22, `GCC_USB_PHY_CFG_AHB2PHY_BCR`=23, `USB30_GDSC`=0, `PCIE_GDSC`=1.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 31 sources/plls; 50 clocks; 2 power domains; 24 resets. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `GPLL0`=0, `GPLL0_OUT_EVEN`=1, `GCC_BLSP1_QUP1_I2C_APPS_CLK_SRC`=5; clocks: `GCC_AHB_PCIE_LINK_CLK`=2, `GCC_BLSP1_AHB_CLK`=3, `GCC_BLSP1_QUP1_I2C_APPS_CLK`=4; power domains: `USB30_GDSC`=0, `PCIE_GDSC`=1; resets: `GCC_BLSP1_QUP1_BCR`=0, `GCC_BLSP1_QUP2_BCR`=1, `GCC_BLSP1_QUP3_BCR`=2.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_GCC_SDX65_H` prevents multiple inclusion, and /* SPDX-License-Identifier: (GPL-2.0-only OR BSD-2-Clause) */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `GCC clocks`, `GCC resets`, `GCC power domains`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the GCC provider and broad SoC consumers such as BLSP/QUP, USB, UFS, PCIe, SDCC, PDM, display, camera, video, GPU, and NoC interconnect blocks; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Reset IDs such as `GCC_BLSP1_QUP1_BCR`=0, `GCC_BLSP1_QUP2_BCR`=1 share the binding file with clock IDs and must be referenced through reset specifiers, not clock specifiers. Power-domain IDs such as `USB30_GDSC`=0, `PCIE_GDSC`=1 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Reset coverage should exercise deassert/assert paths for representative BCR/ARES IDs. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 107 numeric macros; numeric IDs span 0..80 in the exported macro lists.
