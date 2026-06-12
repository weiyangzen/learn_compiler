# Research: sources/linux/drivers/clk/at91/clk-peripheral.c

## Purpose
This file implements two AT91 peripheral clock models: the older PCER/PCDR gate clocks and the newer sam9x5-style PCR-backed peripheral clocks that support per-device dividers, optional rate caps, and limited parent-rate propagation.

## Important APIs/Data Structures
- `struct clk_peripheral` models the simple gate-only path for older SoCs.
- `struct clk_sam9x5_peripheral` adds regmap, PCR layout, divider state, range limits, changeable-parent policy, and suspend metadata.
- `pmc_pcr_lock` is defined here and shared with generated clocks to serialize PCR accesses across the subsystem.
- `clk_sam9x5_peripheral_autodiv()`, `clk_sam9x5_peripheral_determine_rate()`, and `clk_sam9x5_peripheral_set()` are the core helpers for modern peripherals.
- Public constructors are `at91_clk_register_peripheral()` and `at91_clk_register_sam9x5_peripheral()`.

## Control Flow
- The legacy gate path maps IDs to `PCER/PCDR/PCSR` or their `*1` variants depending on whether the ID exceeds 31.
- The sam9x5 path first optionally derives an automatic divider from the configured maximum-rate range, then writes PCR fields under a spinlock to enable or disable the peripheral.
- Recalc reads back the current divider when the clock is enabled; otherwise it may fall back to auto-divider logic based on the parent rate.
- Determine-rate has two variants: one only chooses a divider from the current parent, while the `chg_pid` version can also forward rate requests into a specific changeable parent clock.
- Save/restore records only enable state, then re-enables the peripheral with cached divider settings during resume.

## Dependencies
- Linux common clock APIs, regmap, bitfield helpers, and the AT91 PMC register definitions.
- The SoC-supplied `struct clk_pcr_layout` describing where PID, divider, and command bits live.
- `clk_range` and `at91_clk_pms` helpers from `pmc.h`.
- Setup files like `at91sam9n12.c`, `at91sam9x5.c`, `sama5d2.c`, `sam9x60.c`, and `sam9x7.c` that supply names, IDs, ranges, and flags.

## Integration Points
- Older SoCs such as AT91SAM9G45 and AT91SAM9RL use the simple gate implementation.
- Newer SoCs use the PCR-backed implementation for both uncapped clocks and peripherals that must stay below a bus-specific maximum frequency.
- Shares the PCR lock and register programming model with `clk-generated.c`, so both drivers coordinate on the same hardware block.
- The provider slots populated by SoC setup files are later resolved through `of_clk_hw_pmc_get()` in `pmc.c`.

## Risks
- Auto-divider behavior is stateful: if registration-time parent rates differ from later runtime rates, the initial cached divider may not remain ideal until a fresh rate negotiation occurs.
- `chg_pid` gives one peripheral permission to retune a shared parent, which can create subtle cross-device coupling if misassigned.
- Sparse peripheral IDs and multiple register banks make off-by-one or wrong-bank mistakes high impact.
- Save/restore only preserves enable state, so correctness depends on cached divider values remaining valid across suspend.

## Test/Build Signals
- Build signal: successful compilation confirms consistency of PCR layout fields, legacy PMC register macros, and clock ops wiring.
- Runtime signal: enabling/disabling a peripheral should update the appropriate PCER/PCR bits and reflect through `is_enabled()`.
- Rate signal: capped peripherals should choose dividers that keep outputs at or below their declared `clk_range.max`.
- Suspend/resume signal: enabled PCR-backed peripherals should come back on through `clk_restore_context()` with preserved divider settings.
