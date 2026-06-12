# Research: sources/linux/drivers/clk/at91/pmc.c

## Purpose
This file supplies shared PMC support routines for the AT91 clock subsystem: provider lookup, `pmc_data` allocation, clock-range parsing, and PMC-specific suspend/resume context handling for backup-mode-capable systems.

## Important APIs/Data Structures
- `of_at91_get_clk_range()` parses a two-cell min/max range property into `struct clk_range`.
- `of_clk_hw_pmc_get()` is the provider callback that maps `(type, index)` tuples to the relevant `clk_hw *` inside a `struct pmc_data`.
- `pmc_data_allocate()` allocates a single flexible-array-backed `pmc_data` object and partitions it into core/system/peripheral/generated/programmmable subarrays.
- Under `CONFIG_PM`, `pmc_syscore_ops` and `pmc_register_ops()` wire clock context save/restore into syscore suspend/resume.

## Control Flow
- Range parsing simply reads two indexed `u32` values and optionally fills an output structure.
- Provider lookup switches on PMC clock type (`CORE`, `SYSTEM`, `PERIPHERAL`, `GCK`, `PROGRAMMABLE`) and validates the requested index against the corresponding subarray size, returning `ERR_PTR(-EINVAL)` on invalid requests.
- `pmc_data_allocate()` computes the total number of clock slots, allocates one flexible structure, and then points each subarray into the correct segment of the shared `hwtable`.
- PM support first checks whether the secure RAM “backup suspend” marker is mapped and asserted; only then does it call `clk_save_context()` on suspend and `clk_restore_context()` on resume.
- `pmc_register_ops()` is installed via `postcore_initcall` so the syscore hooks are ready before clocksource consumers relying on preserved PMC state.

## Dependencies
- Linux OF, regmap, syscore, and platform infrastructure.
- The common clock framework’s global `clk_save_context()` / `clk_restore_context()` functions.
- Secure RAM discovery through the `atmel,sama5d2-securam` compatible.
- PMC type constants from `dt-bindings/clock/at91.h`.

## Integration Points
- Every SoC setup file that publishes a PMC provider uses `pmc_data_allocate()` and `of_clk_hw_pmc_get()`.
- `of_at91_get_clk_range()` is shared by the legacy DT compatibility layer when parsing generated/peripheral clock rate caps.
- Suspend/resume support depends on individual clock drivers implementing meaningful save/restore callbacks.

## Risks
- Provider indexing is entirely table-driven; a mismatch between SoC setup allocation sizes and populated IDs yields invalid lookups or silent holes.
- PM context handling is only enabled for selected compatibles and only when the secure RAM marker is present, so backup-mode behavior differs across AT91 families.
- The syscore save/restore hooks operate globally; incorrect or incomplete per-clock callbacks can leave hardware partially restored without this file detecting it.

## Test/Build Signals
- Build signal: exports and prototypes in `pmc.h` must stay consistent with this implementation.
- Runtime signal: successful provider lookups should return the correct `clk_hw` for each `(type, index)` tuple requested by DT consumers.
- Suspend/resume signal: on supported systems entering backup mode should trigger `clk_save_context()`/`clk_restore_context()` via syscore hooks.
- Failure signal: invalid provider requests emit an explicit kernel error from `of_clk_hw_pmc_get()`.
