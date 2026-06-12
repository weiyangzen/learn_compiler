# Research: sources/linux/include/dt-bindings/clock/qcom,x1e80100-gcc.h

## Purpose
This header is the device-tree binding contract for the Qualcomm x1e80100 global clock controller. It assigns stable integer IDs to clocks, resets, and when present power domains so DTS `clocks`, `resets`, and `power-domains` cells can refer to provider entries without embedding provider-private array positions. The file is intentionally declarative: it exports preprocessor constants and include guards, not executable clock logic.

## Important APIs/Data Structures
- Public API surface: `536` parsed `#define` constants plus the include guard (`_DT_BINDINGS_CLK_QCOM_GCC_X1E80100_H`).
- Declared includes: None declared in this header.
- Main definition groups: `GCC clocks`, `GCC power domains`, `GCC resets`.
- Prefix distribution among parsed constants: `GCC` 536.
- Numeric shape: Parsed integer IDs span `0` through `382` across 536 numeric constants; visible gaps: none.

Section details:
- `GCC clocks`: 383 definitions, numeric span `0`-`382`; examples: `GCC_AGGRE_NOC_USB_NORTH_AXI_CLK`, `GCC_AGGRE_NOC_USB_SOUTH_AXI_CLK`, `GCC_AGGRE_UFS_PHY_AXI_CLK`, `GCC_AGGRE_USB2_PRIM_AXI_CLK`, ... , `GCC_USB4_2_PHY_SYS_CLK_SRC`, `GCC_UFS_PHY_RX_SYMBOL_0_CLK_SRC`, `GCC_UFS_PHY_RX_SYMBOL_1_CLK_SRC`, `GCC_UFS_PHY_TX_SYMBOL_0_CLK_SRC`.
- `GCC power domains`: 27 definitions, numeric span `0`-`26`; examples: `GCC_PCIE_0_TUNNEL_GDSC`, `GCC_PCIE_1_TUNNEL_GDSC`, `GCC_PCIE_2_TUNNEL_GDSC`, `GCC_PCIE_3_GDSC`, ... , `GCC_USB4_2_GDSC`, `GCC_USB_0_PHY_GDSC`, `GCC_USB_1_PHY_GDSC`, `GCC_USB_2_PHY_GDSC`.
- `GCC resets`: 126 definitions, numeric span `0`-`125`; examples: `GCC_AV1E_BCR`, `GCC_CAMERA_BCR`, `GCC_DISPLAY_BCR`, `GCC_GPU_BCR`, ... , `GCC_USB4_2_MISC_DP1_MAX_PCLK_BCR`, `GCC_USB4PHY_PHY_PRIM_BCR`, `GCC_USB4PHY_PHY_SEC_BCR`, `GCC_USB4PHY_PHY_TERT_BCR`.

Representative exported names: `GCC_AGGRE_NOC_USB_NORTH_AXI_CLK`, `GCC_AGGRE_NOC_USB_SOUTH_AXI_CLK`, `GCC_AGGRE_UFS_PHY_AXI_CLK`, `GCC_AGGRE_USB2_PRIM_AXI_CLK`, `GCC_AGGRE_USB3_MP_AXI_CLK`, `GCC_AGGRE_USB3_PRIM_AXI_CLK`, `GCC_AGGRE_USB3_SEC_AXI_CLK`, ... , `GCC_USB4_2_MISC_HIA_MSTR_BCR`, `GCC_USB4_2_MISC_AHB_BCR`, `GCC_USB4_2_MISC_DP0_MAX_PCLK_BCR`, `GCC_USB4_2_MISC_DP1_MAX_PCLK_BCR`, `GCC_USB4PHY_PHY_PRIM_BCR`, `GCC_USB4PHY_PHY_SEC_BCR`, `GCC_USB4PHY_PHY_TERT_BCR`.

## Control Flow
There is no runtime control flow in this header. During preprocessing, consumers include the file, the include guard prevents duplicate expansion, and the numeric macros become literal IDs in device-tree sources or in C tables. Runtime behavior is driven by the matching clock/reset provider driver that interprets these IDs after a DTS/DTB consumer passes them through common clock, reset, or power-domain framework calls.

## Dependencies
- C preprocessor support for include guards and integer macro expansion.
- Linux device-tree binding conventions for clock, reset, and power-domain specifier cells.
- Matching provider-side driver tables that use the same numeric IDs as this header.

## Integration Points
- Device-tree source files include this header to write symbolic clock/reset IDs instead of raw integers.
- Clock-controller drivers use the same constants, or arrays indexed by these constants, to register provider outputs with the Linux common clock framework.
- Reset-controller and power-domain consumers use the reset/domain groups when this header defines them; absent groups mean the file only contributes clock IDs.
- The binding is part of the kernel UAPI-like DTS ABI: compiled DTBs may outlive a kernel build, so stable numbering is the integration contract.

## Risks
- The numeric values are ABI: renumbering, reusing a removed slot, or changing section ordering can break existing DTS/DTB users even when the C preprocessor still compiles.
- Qualcomm controller drivers typically index descriptor arrays with these constants, so missing a matching entry can produce probe failures or wrong clock/reset lookup results.

## Test/Build Signals
- A useful build signal is successful preprocessing of DTS files and C drivers that include this header; because it is macro-only, there is no runtime control path inside the header itself.
- Binding-schema validation can catch misspelled constants indirectly when DTS examples or board files include the header and use these IDs in clock/reset specifiers.
- Driver probe logs for the matching Qualcomm clock controller are the runtime signal that every referenced clock, reset, and power-domain ID maps to a registered provider entry.
