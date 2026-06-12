# Research: sources/linux/drivers/clk/berlin/bg2q.c

## Purpose
Registers the clock tree for the Berlin2Q SoC family using the shared Berlin PLL/divider helpers and a BG2Q-specific register map.

## Important APIs/Data Structures
- BG2Q register offsets and global state `clk_data`, `lock`, `gbase`, `cpupll_base`.
- SoC tables: `clk_names[]`, `bg2q_pll_map`, `default_parent_ids[]`, `bg2q_divs[]`, and `bg2q_gates[]`.
- `berlin2q_clock_setup()` and its `CLK_OF_DECLARE`.

## Control Flow
On DT match, `berlin2q_clock_setup()` allocates onecell storage, maps global registers and a separate CPU PLL window, optionally renames the reference clock from DT, registers `syspll` and `cpupll`, then iterates divider and gate tables to create the main leaf clocks. Unlike BG2, it synthesizes `cpu` as a fixed factor from `cpupll` and `twd` as `cpu/3`. Successful registration ends with an `of_clk_hw_onecell` provider.

## Dependencies
- `dt-bindings/clock/berlin2q.h`.
- `berlin2-div`, `berlin2-pll`, and `common.h`.
- Build selection through the Berlin Makefile’s `CONFIG_MACH_BERLIN_BG2Q`.

## Integration Points
- Compatible string `marvell,berlin2q-clk`.
- Supplies a BG2Q-specific PLL map and divider/gate topology to the generic helpers.
- Exposes numeric clock IDs via the onecell provider.

## Risks
- Comments mark missing AVPLL support and missing bypass-switch support as TODOs, so the modeled clock tree is incomplete.
- CPU PLL lives in a separate mapped resource, which adds another failure path and another source of DT dependency.
- As with BG2, successful-path cleanup is absent because registrations are intended to persist for system lifetime.

## Test/Build Signals
- Build signal is conditional linkage as `bg2q.o`.
- Runtime errors are surfaced during mapping and per-leaf registration scans.
- No self-tests are present.
