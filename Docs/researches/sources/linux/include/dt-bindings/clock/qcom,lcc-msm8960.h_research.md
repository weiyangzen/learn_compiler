# Research: sources/linux/include/dt-bindings/clock/qcom,lcc-msm8960.h

## Purpose
Defines the device-tree binding constants for the Qualcomm msm8960 legacy LPASS clock-controller binding. The header gives DTS files and matching clock-controller drivers stable integer IDs for audio serial clocks and resets; it contains no executable logic beyond preprocessor definitions and an include guard.

## Important APIs/data structures
- The exported API is the set of numeric `#define` constants in this header, consumed as device-tree clock/reset/power-domain specifier IDs.
- Primary binding family: `LCC` for audio serial clocks and resets.
- Macro inventory: 32 parsed numeric IDs with dominant prefixes `CODEC` (10), `SPARE` (10), `MI2S` (5), `PCM` (3), `PLL4` (1).
- Section structure: no explicit section comments.
- First exported IDs: `PLL4`=0, `MI2S_OSR_SRC`=1, `MI2S_OSR_CLK`=2, `MI2S_DIV_CLK`=3. Last exported IDs: `SPARE_I2S_SPKR_OSR_CLK`=28, `SPARE_I2S_SPKR_DIV_CLK`=29, `SPARE_I2S_SPKR_BIT_DIV_CLK`=30, `SPARE_I2S_SPKR_BIT_CLK`=31.

## Control flow
There is no runtime control flow in this header. Compile-time flow is simple: after the include guard, the preprocessor exposes 1 sources/plls; 24 clocks; 7 other ids. Consumers pass these constants through device-tree cells, and the clock-controller driver interprets the integer as an array/table index. Representative IDs are sources/plls: `PLL4`=0; clocks: `MI2S_OSR_CLK`=2, `MI2S_DIV_CLK`=3, `MI2S_BIT_DIV_CLK`=4; other ids: `MI2S_OSR_SRC`=1, `PCM_SRC`=6, `SLIMBUS_SRC`=9.

## Dependencies
The file depends only on the C preprocessor: `_DT_BINDINGS_CLK_LCC_MSM8960_H` prevents multiple inclusion, and /* SPDX-License-Identifier: GPL-2.0-only */ declares redistribution terms. There are no `#include` directives in this binding; dependencies are contractual, through DTS `clocks`, `resets`, and `power-domains` cells and the corresponding Qualcomm clock driver that consumes the same numeric order. Local section comments are the macro names themselves separate clocks, resets, and power-domain IDs.

## Integration points
Integrated wherever board or SoC `.dtsi` files include this header and use the macros in `clocks`, `resets`, or `power-domains` properties. The binding must stay aligned with the LPASS/LCC audio clock providers, QDSP6, MI2S/PCM/SPDIF, SoundWire, and audio power-domain consumers; the macro names are the source-level ABI used by device trees while the numeric values are the compiled ABI.

## Risks
The IDs appear as one contiguous-style namespace in the header; inserting new values in the middle would break ABI for existing device trees, so additions should append or use explicit reserved gaps.

## Test/build signals
Build signals are mostly preprocessor and dt-binding integration checks: a kernel or dtbs build must compile DTS files that include this header without undefined macro errors. Driver/table alignment is indicated when every referenced ID resolves to a valid provider entry at boot, with no failed `clk_get`, reset lookup, or power-domain attach messages. This header exports 32 numeric macros; numeric IDs span 0..31 in the exported macro lists.
