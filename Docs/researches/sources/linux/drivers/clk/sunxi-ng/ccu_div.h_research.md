# Research: sources/linux/drivers/clk/sunxi-ng/ccu_div.h

## Purpose
This header defines the divider-oriented SUNXI CCU data structures and macro constructors used to declare divider and M-divider clocks.

## Important APIs/Data Structures
- `struct ccu_div_internal` describes one divider field with shift, width, max, offset, flags, and optional table.
- `struct ccu_div` combines an enable bit, divider field, mux metadata, common CCU state, and optional `fixed_post_div`.
- Macro families such as `SUNXI_CCU_DIV_TABLE`, `SUNXI_CCU_M_WITH_MUX_GATE`, `SUNXI_CCU_M_WITH_GATE`, and `SUNXI_CCU_M_DATA_WITH_MUX_GATE` generate initialized clock objects.
- `hw_to_ccu_div()` downcasts from `clk_hw` to `struct ccu_div`.

## Control Flow
- No direct runtime flow, but these macros determine which features and `clk_ops` each instantiated clock receives.
- Macro variants decide whether a clock gets a gate, mux, lookup table, closest-rate behavior, or parent-data based initialization.

## Dependencies
- Linux clock-provider interfaces.
- Local `ccu_common.h` and `ccu_mux.h`.

## Integration Points
- Included by SoC-specific CCU source files and by `ccu_mp.h`.
- Provides the declarative layer that turns register layouts into `struct ccu_div` objects consumed by `ccu_div.c`.

## Risks
- Macro-heavy initialization can obscure which feature bits or flags are actually being set.
- Several macros encode subtly different parent initialization styles; using the wrong one can break firmware-name versus `clk_hw` parent resolution.

## Test/Build Signals
- Build signal is successful macro expansion in SoC CCU source files.
- Runtime signal is that clocks instantiated from these macros behave correctly under `ccu_div_ops`.
