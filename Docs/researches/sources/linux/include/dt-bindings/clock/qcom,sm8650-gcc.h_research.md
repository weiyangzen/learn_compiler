# Research: sources/linux/include/dt-bindings/clock/qcom,sm8650-gcc.h

## Purpose
This header is the device-tree binding contract for the Qualcomm sm8650 global clock controller. It assigns stable integer IDs to clocks, resets, and when present power domains so DTS `clocks`, `resets`, and `power-domains` cells can refer to provider entries without embedding provider-private array positions. The file is intentionally declarative: it exports preprocessor constants and include guards, not executable clock logic.

## Important APIs/Data Structures
- Public API surface: `238` parsed `#define` constants plus the include guard (`_DT_BINDINGS_CLK_QCOM_GCC_SM8650_H`).
- Declared includes: None declared in this header.
- Main definition groups: `GCC clocks`, `GCC resets`, `GCC power domains`.
- Prefix distribution among parsed constants: `GCC` 230, `PCIE` 4, `UFS` 2, `USB3` 1, `USB30` 1.
- Numeric shape: Parsed integer IDs span `0` through `193` across 238 numeric constants; visible gaps: none.

Section details:
- `GCC clocks`: 194 definitions, numeric span `0`-`193`; examples: `GCC_AGGRE_NOC_PCIE_AXI_CLK`, `GCC_AGGRE_UFS_PHY_AXI_CLK`, `GCC_AGGRE_UFS_PHY_AXI_HW_CTL_CLK`, `GCC_AGGRE_USB3_PRIM_AXI_CLK`, ... , `GCC_GPLL1_AO`, `GCC_GPLL3_AO`, `GCC_GPLL4_AO`, `GCC_GPLL6_AO`.
- `GCC resets`: 36 definitions, numeric span `0`-`35`; examples: `GCC_CAMERA_BCR`, `GCC_DISPLAY_BCR`, `GCC_GPU_BCR`, `GCC_PCIE_0_BCR`, ... , `GCC_USB3PHY_PHY_SEC_BCR`, `GCC_VIDEO_AXI0_CLK_ARES`, `GCC_VIDEO_AXI1_CLK_ARES`, `GCC_VIDEO_BCR`.
- `GCC power domains`: 8 definitions, numeric span `0`-`7`; examples: `PCIE_0_GDSC`, `PCIE_0_PHY_GDSC`, `PCIE_1_GDSC`, `PCIE_1_PHY_GDSC`, `UFS_PHY_GDSC`, `UFS_MEM_PHY_GDSC`, `USB30_PRIM_GDSC`, `USB3_PHY_GDSC`.

Representative exported names: `GCC_AGGRE_NOC_PCIE_AXI_CLK`, `GCC_AGGRE_UFS_PHY_AXI_CLK`, `GCC_AGGRE_UFS_PHY_AXI_HW_CTL_CLK`, `GCC_AGGRE_USB3_PRIM_AXI_CLK`, `GCC_BOOT_ROM_AHB_CLK`, `GCC_CAMERA_AHB_CLK`, `GCC_CAMERA_HF_AXI_CLK`, ... , `PCIE_0_PHY_GDSC`, `PCIE_1_GDSC`, `PCIE_1_PHY_GDSC`, `UFS_PHY_GDSC`, `UFS_MEM_PHY_GDSC`, `USB30_PRIM_GDSC`, `USB3_PHY_GDSC`.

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
