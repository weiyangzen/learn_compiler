# Research: sources/linux/drivers/clk/stm32/clk-stm32-core.h

## Purpose
This header defines the generic data model for the STM32 RCC clock driver family. It describes register-field metadata, per-clock configuration records, runtime wrapper objects for mux/gate/divider/composite clocks, and the public registration/initialization entry points used by SoC-specific RCC drivers.

## Important APIs/data structures
- `struct stm32_mux_cfg`, `struct stm32_gate_cfg`, `struct stm32_div_cfg`: compact register descriptions for selector, gate, and divider fields.
- `struct stm32_composite_cfg`: links mux/gate/divider ids for composite clock instances.
- `struct clock_config`: per-clock registration record containing binding id, security id, typed `clock_cfg` pointer, and a `func` callback that registers one clock.
- `struct clk_stm32_clock_data`: SoC runtime table bundle containing gate counters, gate/mux/divider metadata, and optional `is_multi_mux` callback.
- `struct stm32_rcc_match_data`: top-level SoC descriptor passed from OF match data to `stm32_rcc_init`; carries clock tables, maximum binding, reset data, and optional security/multi-mux policies.
- Runtime wrappers `struct clk_stm32_mux`, `clk_stm32_gate`, `clk_stm32_div`, `clk_stm32_composite`: embed `struct clk_hw` plus RCC base, shared lock, ids, and backpointer to `clk_stm32_clock_data`.
- Public symbols: `stm32_rcc_init`, four `clk_stm32_*_register()` helpers, and the exported `clk_ops` tables.
- Helper macros `STM32_MUX_CFG`, `STM32_GATE_CFG`, `STM32_DIV_CFG`, `STM32_COMPOSITE_CFG`: generate `clock_config` initializers with the appropriate registration callback.

## Control flow
The header itself contains no executable logic, but it defines the control contract the `.c` files follow. A SoC driver builds static register metadata arrays plus static `clk_stm32_*` objects, then fills `clock_config` entries using the macros here. `stm32_rcc_init` later iterates those entries, dispatches into the stored registration function, and the runtime wrappers give the generic ops enough context to read or write the right RCC registers.

The optional hooks in `stm32_rcc_match_data` shape two important flows. `check_security` lets a SoC driver suppress clocks that firmware or firewall policy denies. `multi_mux`/`is_multi_mux` let shared-selector clocks keep sibling `clk_hw` objects synchronized when one parent changes.

## Dependencies
- Depends on `<linux/clk-provider.h>` for `struct clk_hw`, `struct clk_ops`, `struct clk_div_table`, and CCF registration interfaces.
- References `struct clk_stm32_reset_data` from `reset-stm32.h` through `stm32_rcc_match_data`.
- Used by all generic/modern STM32 RCC source files in this subset.

## Integration points
- Included by `clk-stm32-core.c` for the generic implementation.
- Included by `clk-stm32mp13.c`, `clk-stm32mp21.c`, and `clk-stm32mp25.c` to define SoC-specific clock tables.
- Couples clock-provider code to reset-provider setup through the `reset_data` pointer in `stm32_rcc_match_data`.

## Risks
- The API relies on correct casting through the untyped `void *clock_cfg` field in `struct clock_config`; mismatching a macro and the object type would compile in some cases but break at runtime.
- Sentinel ids such as `NO_STM32_MUX`, `NO_STM32_DIV`, `NO_STM32_GATE`, and `NO_ID` are integral to control flow; incorrect ids can silently skip registration or route callbacks into invalid table slots.
- `u16` ids and offsets assume the underlying tables and register layout stay within those ranges.

## Test/build signals
- This header is a compile-time contract. Most regressions surface as build errors in the SoC drivers or in `clk-stm32-core.c`.
- Macro usage is widespread in the SoC files, so signature or field changes would be caught during ordinary kernel builds for STM32 platforms.
- No direct tests exist; confidence comes from successful compilation and probe of the dependent RCC drivers.
