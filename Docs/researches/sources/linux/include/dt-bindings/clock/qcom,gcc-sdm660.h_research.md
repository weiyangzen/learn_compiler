# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-sdm660.h

## Purpose
Defines the device-tree binding constants for the Qualcomm sdm660 global clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for SoC-wide peripheral clocks, resets, and GDSCs; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `GCC` for SoC-wide peripheral clocks, resets, and GDSCs.
- Macro inventory: 152 parsed numeric IDs with dominant prefixes `GCC` (99), `BLSP1` (10), `BLSP2` (10), `UFS` (5), `GPLL0` (3).
- Section structure: no explicit section comments.
- First exported IDs: `BLSP1_QUP1_I2C_APPS_CLK_SRC`=0, `BLSP1_QUP1_SPI_APPS_CLK_SRC`=1, `BLSP1_QUP2_I2C_APPS_CLK_SRC`=2, `BLSP1_QUP2_SPI_APPS_CLK_SRC`=3. Last exported IDs: `GCC_USB_PHY_CFG_AHB2PHY_BCR`=8, `GCC_MSS_RESTART`=9, `GCC_SDCC1_BCR`=10, `GCC_SDCC2_BCR`=11.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 52 sources/plls; 82 clocks; 6 power domains; 12 resets. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `BLSP1_QUP1_I2C_APPS_CLK_SRC`=0, `BLSP1_QUP1_SPI_APPS_CLK_SRC`=1, `BLSP1_QUP2_I2C_APPS_CLK_SRC`=2; clocks: `GCC_AGGRE2_UFS_AXI_CLK`=20, `GCC_AGGRE2_USB3_AXI_CLK`=21, `GCC_BIMC_GFX_CLK`=22; power domains: `PCIE_0_GDSC`=0, `UFS_GDSC`=1, `USB_30_GDSC`=2; resets: `GCC_QUSB2PHY_PRIM_BCR`=0, `GCC_QUSB2PHY_SEC_BCR`=1, `GCC_UFS_BCR`=2.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_MSM_GCC_660_H` prevents multiple inclusion, and /* SPDX-License-Identifier: GPL-2.0 */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are the macro names themselves separate clocks, resets, and power-domain IDs.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the GCC provider and broad SoC consumers such as BLSP/QUP, USB, UFS, PCIe, SDCC, PDM, display, camera, video, GPU, and NoC interconnect blocks; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Reset IDs such as `GCC_QUSB2PHY_PRIM_BCR`=0, `GCC_QUSB2PHY_SEC_BCR`=1 share the binding file with clock IDs and must be referenced through reset specifiers, not clock specifiers. Power-domain IDs such as `PCIE_0_GDSC`=0, `UFS_GDSC`=1 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Reset coverage should exercise deassert/assert paths for representative BCR/ARES IDs. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 152 numeric macros; numeric IDs span 0..133 in the exported macro lists.
