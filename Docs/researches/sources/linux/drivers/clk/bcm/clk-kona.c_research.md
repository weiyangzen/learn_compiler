# Research: sources/linux/drivers/clk/bcm/clk-kona.c

## Purpose
Implements the runtime behavior for Broadcom Kona peripheral clocks and CCU policy management. It handles serialized MMIO access, protected write enable/disable, gate control, divider programming, selector switching, trigger commits, and CCF callbacks.

## Important APIs/Data Structures
- Low-level helpers: `__ccu_read()`, `__ccu_write()`, `ccu_lock()`, `__ccu_write_enable()`, `__ccu_wait_bit()`.
- Policy functions: `__ccu_policy_engine_start()`, `__ccu_policy_engine_stop()`, `policy_init()`.
- Gate/divider/selector helpers: `__gate_commit()`, `clk_gate()`, `divider_write()`, `selector_write()`, `round_rate()`, `clk_recalc_rate()`.
- CCF-facing ops: `kona_peri_clk_ops`.
- Exported initialization hook: `kona_ccu_init()`.

## Control Flow
During CCU bring-up, `kona_ccu_init()` locks the CCU, enables protected writes, and calls `__kona_clk_init()` for each registered clock. Peripheral clock init applies policy bits, gate defaults, hysteresis, divider state, optional pre-divider state, and selector state, using triggers where required. At runtime, CCF callbacks route through generic helpers: enable/disable hits `clk_gate()`, recalc/round/determine compute rates from fixed or fractional divider metadata, `set_parent()` writes selector fields and commits via trigger, and `set_rate()` computes a scaled divisor then programs the divider register with gate-enable/trigger/restore sequencing.

## Dependencies
- Structural definitions from `clk-kona.h`.
- CCF core plus kernel MMIO, delays, and `string_choices.h` for readable error messages.
- Assumes `clk-kona-setup.c` has already validated metadata enough to make `BUG_ON()` assumptions reasonable.

## Integration Points
- Serves as the execution engine behind all Kona CCUs registered through `kona_dt_ccu_setup()`.
- Exposes `kona_peri_clk_ops` used by `KONA_CLK()` entries in SoC-specific CCU tables.

## Risks
- Several paths use `BUG_ON()` for invariant violations, so malformed metadata can escalate to hard failure instead of clean error returns.
- Policy engine stop/start sequencing and trigger polling are timing-sensitive and hardware-specific.
- `round_rate()` and scaled-divider math assume the combined fractional widths stay within the validated range; incorrect setup data can still skew rates.
- Gating and selector writes temporarily force software-managed enable states, which can interact poorly with undocumented hardware quirks.

## Test/Build Signals
- No unit tests or KUnit coverage appear in this file.
- Runtime diagnostics are good: warnings on stuck bits and errors on gate/trigger/policy failures.
- Build signal is the exported `kona_peri_clk_ops` and `kona_ccu_init()` consumed by setup and SoC description code.
