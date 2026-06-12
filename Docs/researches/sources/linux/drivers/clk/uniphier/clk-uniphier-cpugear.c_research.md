# Research: sources/linux/drivers/clk/uniphier/clk-uniphier-cpugear.c

## Purpose
This file implements UniPhier CPU gear clocks, which are mux-like clocks that switch between predefined CPU frequency gears through a status/set/update register triplet.

## Important APIs/data structures
- `struct uniphier_clk_cpugear`: runtime object holding `clk_hw`, regmap, register base, and selection mask.
- `uniphier_clk_cpugear_set_parent()`: writes the new gear, sets the update bit, and polls until hardware clears it.
- `uniphier_clk_cpugear_get_parent()`: reads current gear from the status register and validates it against parent count.
- `uniphier_clk_cpugear_ops`: uses mux-style determine-rate plus custom get/set-parent.
- `uniphier_clk_register_cpugear()`: allocator/registrar.

## Control flow
Registration allocates the runtime object, fills parent names from the descriptor, marks the clock `CLK_SET_RATE_PARENT`, and registers it with `devm_clk_hw_register()`.

At runtime, parent changes write the selected index into the `SET` register using `gear->mask`, then trigger hardware application by setting `UNIPHIER_CLK_CPUGEAR_UPD_BIT` in the `UPD` register. The function polls until that bit clears. Reading the current parent fetches the `STAT` register and masks the selection.

## Dependencies
- Regmap for all register writes and polling.
- Common clock framework mux helper `__clk_mux_determine_rate`.
- `clk-uniphier.h` for descriptor data layout.

## Integration points
- System clock data tables in `clk-uniphier-sys.c` declare `UNIPHIER_CLK_CPUGEAR` entries consumed here.
- CPU and interconnect DVFS flows depend on the gear selection behavior implemented here.

## Risks
- The code assumes the raw index fits under `mask` and maps directly to parent order.
- Poll timeout is only `1` microsecond total in `regmap_read_poll_timeout`, which is very tight and depends on the macro’s argument semantics; slow hardware could fail spuriously.
- `get_parent()` returns negative error codes through a `u8` return type on failure, relying on CCF conventions rather than strong typing.

## Test/build signals
- Build signal: this file supplies the CPUGEAR registration arm in `clk-uniphier-core.c`.
- Runtime signal: successful parent switches require the update bit to clear after writes.
- Runtime signal: invalid status values should surface as parent-read errors rather than selecting an out-of-range parent.
