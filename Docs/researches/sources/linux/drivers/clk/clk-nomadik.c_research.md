# Research: sources/linux/drivers/clk/clk-nomadik.c

## Purpose
Implements the Nomadik SRC clock block: early SRC hardware initialization, two PLL clocks, a large set of SRC gate clocks, an optional debugfs visibility interface, and a reboot notifier that forces crystal availability during restart.

## Important APIs/data structures
- Global SRC state:
  `src_base`, `src_lock`, reboot notifier, and boot snapshot registers for debugfs.
- `struct clk_pll`: clock object with PLL ID 1 or 2.
- `struct clk_src`: gate clock object with logical ID, bank selection, and bit mask.
- Ops:
  `pll_clk_ops` and `src_clk_ops`.
- DT entry points:
  `of_nomadik_pll_setup()`, `of_nomadik_hclk_setup()`, and `of_nomadik_src_clk_setup()`.

## Control flow
- `nomadik_src_init()` discovers the SRC node, maps registers, programs all timer clocks to use TIMCLK, optionally disables SXTALO/MXTALO based on DT booleans, and registers the reboot notifier.
- PLL clocks:
  `pll_clk_enable()` / `disable()` manipulate `SRC_PLLCR`, with PLL1 respecting override mode and PLL2 using its own enable bit;
  `pll_clk_recalc_rate()` decodes multiplier/divider fields from `SRC_PLLFR`.
- SRC clocks are not read-modify-write gates.
  `src_clk_enable()` writes a single bit to the enable register and busy-waits for status;
  `src_clk_disable()` writes to the disable register and waits for clear;
  `src_clk_is_enabled()` reads the status bank directly.
- `src_clk_register()` marks clock ID 2 (`HCLKSDRAM`) as `CLK_IGNORE_UNUSED` to avoid force-disabling SDRAM.
- Under `CONFIG_DEBUG_FS`, `nomadik_src_clk_init_debugfs()` snapshots boot-state registers and exposes a `nomadik-src-clk` file showing boot/current/requested enable states.
- DT setup functions lazily call `nomadik_src_init()` if needed, register the corresponding clock type, and publish simple providers.

## Dependencies
- Common clock framework.
- DT mapping and early `CLK_OF_DECLARE`.
- Debugfs/seq_file when enabled.
- Reboot notifier framework.

## Integration points
- Multiple DT node types can reference the same shared `src_base` mapping.
- The reboot notifier ensures the main crystal is available for restart even if external-oscillator policies disabled it earlier.
- Debugfs provides operational visibility for the whole SRC gate matrix.

## Risks
- Several operations use unbounded busy waits for status changes.
- The file relies on global singleton state and early init ordering.
- There are small visible source duplications in the extracted file, so edits should be checked carefully for accidental textual corruption.
- Clock tree behavior depends on undocumented or board-specific oscillator override policies expressed via DT booleans.

## Test/build signals
- Early boot registration via multiple `CLK_OF_DECLARE` hooks.
- Optional debugfs output is a runtime diagnostic signal.
- No dedicated automated tests in this subset.
