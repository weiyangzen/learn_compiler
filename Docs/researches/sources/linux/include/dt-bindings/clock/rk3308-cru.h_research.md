# Research: sources/linux/include/dt-bindings/clock/rk3308-cru.h

## Purpose
This header defines the Rockchip RK3308 CRU binding IDs. The exported constants identify PLLs, special clocks, bus gates, peripheral clocks, and reset lines used by DTS nodes that consume the SoC clock/reset provider. The file is intentionally declarative: it exports preprocessor constants and include guards, not executable clock logic.

## Important APIs/Data Structures
- Public API surface: `341` parsed `#define` constants plus the include guard (`_DT_BINDINGS_CLK_ROCKCHIP_RK3308_H`).
- Declared includes: None declared in this header.
- Main definition groups: `core clocks`, `sclk (special clocks)`, `soft-reset indices`.
- Prefix distribution among parsed constants: `SRST` 148, `SCLK` 108, `PCLK` 45, `HCLK` 23, `ACLK` 10, `PLL` 4, `ARMCLK` 1, `DCLK` 1.
- Numeric shape: Parsed integer IDs span `0` through `234` across 341 numeric constants; visible gaps: 173-189.

Section details:
- `core clocks`: 5 definitions, numeric span `1`-`5`; examples: `PLL_APLL`, `PLL_DPLL`, `PLL_VPLL0`, `PLL_VPLL1`, `ARMCLK`.
- `sclk (special clocks)`: 188 definitions, numeric span `14`-`234`; examples: `USB480M`, `SCLK_RTC32K`, `SCLK_PVTM_CORE`, `SCLK_UART0`, ... , `PCLK_PWM1`, `PCLK_PWM2`, `PCLK_CAN`, `PCLK_OWIRE`.
- `soft-reset indices`: 148 definitions, numeric span `0`-`153`; examples: `SRST_CORE0_PO`, `SRST_CORE1_PO`, `SRST_CORE2_PO`, `SRST_CORE3_PO`, ... , `SRST_I2S1_2CH_H`, `SRST_I2S1_2CH_M`, `SRST_VAD_H`, `SRST_ACODEC_P`.

Representative exported names: `PLL_APLL`, `PLL_DPLL`, `PLL_VPLL0`, `PLL_VPLL1`, `ARMCLK`, `USB480M`, `SCLK_RTC32K`, ... , `SRST_I2S3_8CH_RX_M`, `SRST_I2S0_2CH_H`, `SRST_I2S0_2CH_M`, `SRST_I2S1_2CH_H`, `SRST_I2S1_2CH_M`, `SRST_VAD_H`, `SRST_ACODEC_P`.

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
- Rockchip CRU headers use separated numeric bands for PLLs, SCLK/ACLK/PCLK/HCLK gates, and resets; filling apparent gaps without checking provider tables can collide with reserved hardware indices.

## Test/Build Signals
- A useful build signal is successful preprocessing of DTS files and C drivers that include this header; because it is macro-only, there is no runtime control path inside the header itself.
- Binding-schema validation can catch misspelled constants indirectly when DTS examples or board files include the header and use these IDs in clock/reset specifiers.
- For Rockchip CRU headers, boot tests that exercise UART, MMC, display/video, and reset consumers give practical coverage for the major ID bands.
