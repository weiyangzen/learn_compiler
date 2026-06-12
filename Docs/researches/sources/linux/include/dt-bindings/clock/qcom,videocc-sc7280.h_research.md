# Research: sources/linux/include/dt-bindings/clock/qcom,videocc-sc7280.h

## Purpose
This header is the device-tree binding contract for the Qualcomm videocc video clock controller. It assigns stable integer IDs to clocks, resets, and when present power domains so DTS `clocks`, `resets`, and `power-domains` cells can refer to provider entries without embedding provider-private array positions. The file is intentionally declarative: it exports preprocessor constants and include guards, not executable clock logic.

## Important APIs/Data Structures
- Public API surface: `14` parsed `#define` constants plus the include guard (`_DT_BINDINGS_CLK_QCOM_VIDEO_CC_SC7280_H`).
- Declared includes: None declared in this header.
- Main definition groups: `VIDEO_CC clocks`, `VIDEO_CC power domains`.
- Prefix distribution among parsed constants: `VIDEO` 12, `MVS0` 1, `MVSC` 1.
- Numeric shape: Parsed integer IDs span `0` through `11` across 14 numeric constants; visible gaps: none.

Section details:
- `VIDEO_CC clocks`: 12 definitions, numeric span `0`-`11`; examples: `VIDEO_PLL0`, `VIDEO_CC_IRIS_AHB_CLK`, `VIDEO_CC_IRIS_CLK_SRC`, `VIDEO_CC_MVS0_AXI_CLK`, ... , `VIDEO_CC_SLEEP_CLK_SRC`, `VIDEO_CC_VENUS_AHB_CLK`, `VIDEO_CC_XO_CLK`, `VIDEO_CC_XO_CLK_SRC`.
- `VIDEO_CC power domains`: 2 definitions, numeric span `0`-`1`; examples: `MVS0_GDSC`, `MVSC_GDSC`.

Representative exported names: `VIDEO_PLL0`, `VIDEO_CC_IRIS_AHB_CLK`, `VIDEO_CC_IRIS_CLK_SRC`, `VIDEO_CC_MVS0_AXI_CLK`, `VIDEO_CC_MVS0_CORE_CLK`, `VIDEO_CC_MVSC_CORE_CLK`, `VIDEO_CC_MVSC_CTL_AXI_CLK`, `VIDEO_CC_SLEEP_CLK`, `VIDEO_CC_SLEEP_CLK_SRC`, `VIDEO_CC_VENUS_AHB_CLK`, `VIDEO_CC_XO_CLK`, `VIDEO_CC_XO_CLK_SRC`, `MVS0_GDSC`, `MVSC_GDSC`.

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
