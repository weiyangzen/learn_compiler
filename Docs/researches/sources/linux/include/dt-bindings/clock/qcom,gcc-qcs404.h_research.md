# Research: sources/linux/include/dt-bindings/clock/qcom,gcc-qcs404.h

## Purpose
Defines the device-tree binding constants for the Qualcomm qcs404 global clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for SoC-wide peripheral clocks, resets, and GDSCs; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `GCC` for SoC-wide peripheral clocks, resets, and GDSCs.
- Macro inventory: 171 parsed numeric IDs with dominant prefixes `GCC` (169), `MDSS` (1), `OXILI` (1).
- Section structure: `Indexes for GDSCs`.
- First exported IDs: `GCC_APSS_AHB_CLK_SRC`=0, `GCC_BLSP1_QUP0_I2C_APPS_CLK_SRC`=1, `GCC_BLSP1_QUP0_SPI_APPS_CLK_SRC`=2, `GCC_BLSP1_QUP1_I2C_APPS_CLK_SRC`=3. Last exported IDs: `GCC_PCIE_0_PIPE_ARES`=21, `GCC_WDSP_RESTART`=22, `MDSS_GDSC`=0, `OXILI_GDSC`=1.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 52 sources/plls; 94 clocks; 2 power domains; 23 resets. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `GCC_APSS_AHB_CLK_SRC`=0, `GCC_BLSP1_QUP0_I2C_APPS_CLK_SRC`=1, `GCC_BLSP1_QUP0_SPI_APPS_CLK_SRC`=2; clocks: `GCC_APSS_AHB_CLK`=22, `GCC_APSS_AXI_CLK`=23, `GCC_BIMC_APSS_AXI_CLK`=24; power domains: `MDSS_GDSC`=0, `OXILI_GDSC`=1; resets: `GCC_GENI_IR_BCR`=0, `GCC_USB_HS_BCR`=1, `GCC_USB2_HS_PHY_ONLY_BCR`=2.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_QCOM_GCC_QCS404_H` prevents multiple inclusion, and /* SPDX-License-Identifier: GPL-2.0 */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are `Indexes for GDSCs`.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the GCC provider and broad SoC consumers such as BLSP/QUP, USB, UFS, PCIe, SDCC, PDM, display, camera, video, GPU, and NoC interconnect blocks; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
Some numeric values are reused across categories, which is normal for separate clock/reset/GDSC index spaces but dangerous if a consumer mixes the phandle cell type. Reset IDs such as `GCC_GENI_IR_BCR`=0, `GCC_USB_HS_BCR`=1 share the binding file with clock IDs and must be referenced through reset specifiers, not clock specifiers. Power-domain IDs such as `MDSS_GDSC`=0, `OXILI_GDSC`=1 are a separate provider namespace; wrong use can leave GDSCs unmanaged or incorrectly voted.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. Reset coverage should exercise deassert/assert paths for representative BCR/ARES IDs. Power-domain coverage should confirm the listed GDSCs can be enabled and collapsed by their consumers. This header exports 171 numeric macros; numeric IDs span 0..146 in the exported macro lists.
