# Research: sources/linux/drivers/clk/ralink/clk-mt7621.c

## Purpose
This file implements MT7621 clock and reset support. It provides an early OF clock provider for base clocks, a later platform-driver phase that registers fixed and gated clocks, and a reset controller backed by the SoC syscon block.

## Important APIs/Data Structures
- `struct mt7621_clk_priv` holds syscon regmaps for `sysc` and `memc`.
- `struct mt7621_clk`, `struct mt7621_fixed_clk`, and `struct mt7621_gate` model recalculated, fixed-rate, and gate clocks.
- Base clocks are `xtal`, `cpu`, and `bus`; rates are derived from sysc/memc registers.
- Gate operations use `regmap_update_bits()` on `SYSC_REG_CLKCFG1`.
- `struct mt7621_rst` plus `reset_control_ops` exports 32 reset lines.

## Control Flow
Early boot uses `CLK_OF_DECLARE_DRIVER()` to call `mt7621_clk_init()`, which acquires syscon regmaps, registers base clocks, and publishes an OF clock provider. Later, the platform driver probe reuses the early base clocks, adds fixed and gate clocks, initializes the reset controller, and installs a devm-backed provider for the full clock set.

## Dependencies
The implementation depends on `MFD_SYSCON`, regmap, the common clock framework, reset-controller APIs, and MT7621 DT binding headers for clocks and resets.

## Integration Points
It matches `mediatek,mt7621-sysc` and looks up a `ralink,memctl` phandle for CPU PLL data. Consumers see clock IDs from `mt7621-clk.h` and reset IDs from `mt7621-reset.h`.

## Risks
Clock rates are inferred from hardware strap/configuration registers; any decode error gives system-wide timing problems. The split early/probe registration path also assumes the base clocks remain valid until the platform driver finishes.

## Test/Build Signals
Build signals are successful compilation with syscon/regmap/reset subsystems enabled. Runtime signals are correct xtal/CPU/bus rate reporting, working gate toggles, and functional reset assert/deassert behavior.
