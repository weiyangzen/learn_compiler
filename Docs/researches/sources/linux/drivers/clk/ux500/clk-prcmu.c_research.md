# Research: sources/linux/drivers/clk/ux500/clk-prcmu.c

## Purpose
This file implements PRCMU-managed clocks for Ux500, including plain gates, scalable clocks with rate changes, clocks that request higher operating points, and special external `clkout` outputs.

## Important APIs/Data Structures
- `struct clk_prcmu` stores the PRCMU clock selector and whether an OPP request is active.
- `struct clk_prcmu_clkout` stores `clkout` source and divider programming.
- `clk_prcmu_*` ops wrap PRCMU firmware services such as `prcmu_request_clock()`, `prcmu_clock_rate()`, `prcmu_round_clock_rate()`, and `prcmu_set_clock_rate()`.
- `clk_reg_prcmu_*()` constructor family exports multiple policy variants: scalable, gate-only, rate-only, OPP-gated, voltage-boosted, and `clkout`.

## Control Flow
- `clk_reg_prcmu()` allocates a `clk_prcmu`, optionally pushes an initial rate to firmware, sets up `clk_init_data`, and registers a `clk_hw`.
- Prepare/unprepare either request the clock directly or first request APE OPP or APE OPP voltage, then release that requirement on disable.
- `clkout` clocks are separate: prepare programs `prcmu_config_clkout()`, unprepare disables by programming divider `0`, and parent changes are pushed immediately if the clock is already prepared.

## Dependencies
- Depends on the DBX500 PRCMU firmware API and the common clock framework.
- Uses the local `clk.h` prototypes so board-level code can instantiate the correct variant.

## Integration Points
- `u8500_of_clk.c` uses these helpers to populate the PRCMU clock provider and the DT-driven `clkout` provider.
- Clock names such as `sdmmcclk`, `tvclk`, `armss`, and `clkout1` become the parents for PRCC, PMIC, and peripheral clocks.

## Risks
- Initial `prcmu_set_clock_rate()` in the constructor ignores return status.
- Registration failure collapses all errors to `-ENOMEM`, which obscures root cause.
- `clkout` only accepts clock names `clkout1` and `clkout2`; wrong names fail hard.
- OPP bookkeeping is local state, so mismatched prepare/unprepare sequencing could leak QoS requirements if future changes bypass this layer.

## Test/Build Signals
- Build success requires PRCMU headers and common clock framework symbols.
- Runtime signals are successful clock provider registration, correct rate reporting via PRCMU firmware, and no leaked OPP requirements when consumers disable clocks.
