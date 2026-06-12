# Research: sources/linux/drivers/clk/tegra/clk-periph-gate.c

## Purpose
Implements Tegra peripheral gate clocks backed by CAR enable/reset registers, including reference counting and a few hardware-specific workarounds.

## Important APIs/data structures
- `struct tegra_clk_periph_gate` from the shared Tegra clock headers.
- Global `periph_ref_lock`: serializes enable-reference updates.
- Core callbacks:
  - `clk_periph_is_enabled()`
  - `clk_periph_enable_locked()/disable_locked()`
  - `clk_periph_enable()/disable()`
  - `clk_periph_disable_unused()`
- `tegra_clk_register_periph_gate()`: exported constructor.

## Control flow
Registration resolves the correct CAR register bank, allocates the gate structure, attaches `tegra_clk_periph_gate_ops`, and registers the clock. Runtime enable/disable paths maintain a shared reference count array indexed by hardware clock number, so duplicate gate objects or critical duplicates do not spuriously disable hardware. The locked helper writes enable set/clear registers and applies delay/workaround logic, including an APB flush via `tegra_read_chipid()` and the `WAR_1005168` level-2 gate override sequence when flagged.

## Dependencies
- Shared Tegra clock headers and CAR bank lookup.
- CCF gate semantics.
- Tegra fuse helper `tegra_read_chipid()` for APB write flushing.

## Integration points
- Used by broader Tegra peripheral composite clocks and direct gate-only registrations.
- Cooperates with shared `enable_refcnt` arrays supplied by callers.

## Risks
- Reference counting is global by clock number; misuse of `enable_refcnt` storage by callers can break gating across aliases.
- Hardware workaround flags materially change sequencing and are easy to misapply.
- `disable_unused()` intentionally behaves differently from `disable()` to tolerate duplicate critical clocks, which makes reasoning about unused-clock shutdown less obvious.

## Test/build signals
- Built unconditionally in the Tegra clock core.
- Runtime validation includes correct enable-count behavior across duplicate gate objects and stable peripheral access after gate transitions.
- No selftests; gate sequencing issues show up as peripheral hangs or clock-debug anomalies.
