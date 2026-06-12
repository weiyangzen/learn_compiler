# Research: sources/linux/drivers/clk/sprd/gate.c

## Purpose
This file implements the Spreadtrum gate-clock behaviors for three hardware styles: direct read/modify/write gates, set/clear register gates, and PLL gates that require a preparation delay. It is the enable/disable backbone for most leaf clocks in the SC986x drivers.

## Important APIs/Data Structures
The implementation centers on `struct sprd_gate` from `gate.h`, using fields such as `enable_mask`, `sc_offset`, `flags`, and `udelay`. The internal helpers are `clk_gate_toggle()` for simple gates and `clk_sc_gate_toggle()` for set/clear gates. Exported operation tables are `sprd_gate_ops`, `sprd_sc_gate_ops`, and `sprd_pll_sc_gate_ops`.

## Control Flow
For ordinary gates, `.enable` and `.disable` call `clk_gate_toggle()`, which reads the register, applies `CLK_GATE_SET_TO_DISABLE` polarity if needed, and writes back the modified value. For set/clear hardware, `.enable` and `.disable` instead write the mask to either `reg + sc_offset` or `reg + 2 * sc_offset`. PLL-style gates use `.prepare` plus a fixed `udelay` before use and `.unprepare` to disable. `sprd_gate_is_enabled()` reads the base register and also short-circuits to disabled for `SPRD_GATE_NON_AON` clocks when their parent is not powered.

## Dependencies
This file depends on regmap, common-clock gate flag conventions from `clk-provider.h`, and valid `regmap` installation by the shared probe path. The `SPRD_GATE_NON_AON` logic additionally depends on correct parent linkage so it can query parent enable state safely.

## Integration Points
The gate ops are referenced by the declaration macros in `gate.h`, and the SoC drivers use those macros extensively for PMU, AON, MM, camera, VSP, display, and AP gate domains. PLL gate variants in SC9863A use the delayed prepare path to satisfy analog block startup timing.

## Risks
Like `div.c`, the code ignores `regmap_*` return values. `sprd_gate_is_enabled()` reads only the base register even for set/clear hardware, so it depends on that base register reflecting latched state correctly. The `SPRD_GATE_NON_AON` optimization can also hide real register state when parent enable tracking is wrong.

## Test/Build Signals
Runtime evidence comes from successful peripheral power sequencing and accurate `clk_is_enabled()` behavior across direct, set/clear, and PLL-delayed gates. Build signals are the exported ops resolving for every macro-instantiated gate object in the SoC sources.
