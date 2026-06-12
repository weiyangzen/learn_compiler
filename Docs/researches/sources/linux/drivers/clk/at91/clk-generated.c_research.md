# Research: sources/linux/drivers/clk/at91/clk-generated.c

## Purpose
This file implements AT91 generated clocks (GCKs), which are per-peripheral programmable clocks backed by the PMC PCR register block. It provides enable/disable control, parent selection, divider programming, rate selection, and suspend/resume state handling.

## Important APIs/Data Structures
- `struct clk_generated` stores the PMC regmap, PCR layout, divider, current parent selector, optional mux table, legal rate range, and power-management snapshot.
- `clk_generated_set()` is the low-level PCR programming helper shared by enable and restore paths.
- `clk_generated_determine_rate()` is the main policy routine. It evaluates fixed parents first, then optionally a designated changeable parent (`chg_pid`) for devices allowed to retune their source PLL.
- `clk_generated_startup()` seeds cached parent/divider state from hardware at registration time.
- `at91_clk_register_generated()` is the exported constructor used by SoC setup code and the legacy `dt-compat.c` path.

## Control Flow
- Registration validates parents, allocates the object, copies the range/layout metadata, reads the current hardware parent/divider with `clk_generated_startup()`, then registers the `clk_hw`.
- Enable and disable select the target peripheral ID in PCR, then update `GCKDIV`, `GCKCSS`, `GCKEN`, and command bits under the shared PCR spinlock.
- Recalc rate divides the parent rate by `gckdiv + 1`, matching the hardware encoding.
- Determine-rate clamps requests into the configured range, searches all non-changeable parents for the closest divider-based result, and then optionally forwards rate requests into one changeable parent such as an audio PLL source.
- Save/restore only track enable state; restore reapplies cached divider/parent settings if the clock was enabled before suspend.

## Dependencies
- Linux clock framework helpers including parent iteration, `clk_hw_forward_rate_request()`, and mux-table translation helpers.
- PMC PCR register semantics from `<linux/clk/at91_pmc.h>` and the SoC-specific `struct clk_pcr_layout`.
- Shared `pmc_pcr_lock` passed in from setup code to serialize PCR accesses across generated and peripheral clocks.
- SoC-specific parent lists, ranges, and mux tables prepared by files such as `sama5d2.c`, `sam9x60.c`, and `sam9x7.c`.

## Integration Points
- Used heavily by newer AT91 SoC setup files to create per-device generic clocks for SDMMC, TCB, CAN, LCD, audio, and similar peripherals.
- Interacts with changeable-parent PLLs by requesting parent rate changes only for explicitly authorized parent slots.
- Shares the same PCR block and lock with sam9x5-style peripherals, so correctness depends on a consistent PCR layout and serialization across files.
- Legacy OF compatibility registration in `dt-compat.c` builds the same objects from child nodes under older bindings.

## Risks
- The driver caches `parent_id` and `gckdiv`, so if firmware or another agent mutates PCR after registration the software model diverges until a restart or explicit reconfiguration.
- `chg_pid` is a policy escape hatch that permits parent retuning; assigning it to the wrong parent can let one peripheral disturb a shared source unexpectedly.
- Divider search uses `DIV_ROUND_CLOSEST`; if a consumer assumes floor-only behavior it may observe a slightly faster-than-requested clock.
- Any mistake in the PCR layout masks or mux tables writes the wrong bits to the shared peripheral control register block.

## Test/Build Signals
- Build signal: successful compilation requires consistent `struct clk_pcr_layout` fields and AT91 PCR macros.
- Runtime signal: generated clocks should preserve current hardware parent/divider on registration and honor enable/disable and rate requests through PCR updates.
- Suspend/resume signal: enabled GCKs should restore after `clk_restore_context()` if their provider participates in PMC suspend handling.
- Failure signal: out-of-range rates or missing parents cause `determine_rate()`/`set_rate()` to fail with `-EINVAL`, preventing registration-time misconfiguration from propagating silently.
