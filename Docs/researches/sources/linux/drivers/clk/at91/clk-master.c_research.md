# Research: sources/linux/drivers/clk/at91/clk-master.c

## Purpose
This file implements the AT91 master clock domain, covering both the traditional two-stage prescaler/divider model and the newer SAMA7G5 multi-master controller. It also contains notifier logic that protects downstream consumers from transient overclocking during parent PLL rate changes.

## Important APIs/Data Structures
- `struct clk_master` stores the PMC regmap, layout, characteristic tables, cached divider/parent values, optional mux table, safe divider, and suspend state.
- `clk_master_div_set()` is the critical low-level helper that rewrites the divider field and waits for `MCKRDY`/`MCKXRDY`.
- `clk_master_div_notifier_fn()` temporarily switches to `safe_div` before a parent rate change and then restores the fastest legal divider afterward.
- `clk_sama7g5_master_*` helpers implement the newer `MCR_V2` path with per-master IDs, mux tables, and direct enable bits.
- Public constructors include `at91_clk_register_master_pres()`, `at91_clk_register_master_div()`, and `at91_clk_sama7g5_register_master()`.

## Control Flow
- Traditional master clocks split into a prescaler stage and a divider stage. Each stage has its own `clk_ops`, but both use the same readiness polling and shared `struct clk_master`.
- Recalc/save/restore paths read the hardware `MCKR` value under a spinlock, derive prescaler or divisor behavior from `clk_master_layout`, and validate firmware-restored state after suspend.
- When a master-div clock is registered with `safe_div`, a notifier is attached so pre-rate-change events force an underclocked safe divider before parent PLL retuning, then post-rate-change recomputes the fastest legal divider within the SoC’s maximum output range.
- The SAMA7G5 implementation bypasses `MCKR` and instead programs `AT91_PMC_MCR_V2` with master ID, parent CSS, divider, command, and enable bits.
- SAMA7G5 determine-rate searches all parents and divider values, optionally forwarding requests into one changeable parent.

## Dependencies
- Linux common clock framework plus rate-change notifier support.
- PMC register definitions for `MCKR`, `MCR_V2`, and readiness bits.
- SoC-specific `clk_master_layout` and `clk_master_characteristics` instances supplied by setup files or exported at the end of this file.
- Shared spinlocks provided by SoC setup code to serialize PMC writes.

## Integration Points
- All SoC setup files in this directory use this implementation to build `masterck_pres` and `masterck_div`, while newer SAMA7-class code uses the `MCR_V2` registration path.
- The notifier path is specifically designed to interoperate with retunable PLL implementations such as `clk-sam9x60-pll.c`.
- Output ranges from this file enforce CPU/bus-safe master rates chosen by higher-level SoC tables.
- Suspend/resume support in `pmc.c` ultimately relies on these save/restore callbacks for master clock correctness.

## Risks
- This is one of the most safety-critical files in the subtree: wrong divider transitions can overclock CPU, memory, or bus domains during live parent changes.
- The notifier logic stores a single global `master_div` reference, so only one safe-divider-managed master-div instance is expected in this design.
- Traditional and SAMA7G5 flows share concepts but not register formats; mixing layout/ops incorrectly would corrupt hardware state.
- Warning-only restore checks mean firmware drift after suspend is detected but not automatically repaired in the non-changeable paths.

## Test/Build Signals
- Build signal: compile-time agreement between master layouts, characteristics, notifier APIs, and PMC register definitions.
- Runtime signal: divider or prescaler changes should wait for ready bits and produce rates inside the per-SoC output range tables.
- Reparent signal: on retunable-parent systems, the notifier should switch to `safe_div` before PLL changes and restore the best legal divider afterward.
- Suspend/resume signal: save/restore paths should either reapply or warn about mismatched `MCKR`/`MCR_V2` state after context restoration.
