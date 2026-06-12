# Research: sources/linux/drivers/clk/clk-lan966x.c

## Purpose
Registers generic clock-controller outputs for Microchip LAN966x/LAN969x SoCs. It exposes programmable generic clocks with selectable parent and prescaler plus optional extra gate clocks sourced from a second MMIO region.

## Important APIs/data structures
- `struct lan966x_gck`: `clk_hw` plus register pointer for one generic clock.
- `struct lan966x_match_data`: per-compatible description of names, extra gate descriptors, and clock counts.
- `lan966x_gck_ops`: enable/disable, set/recalc/determine rate, set/get parent.
- `lan966x_gck_pdata[]`: common parent set using firmware names `cpu`, `ddr`, and `sys`.
- Per-SoC descriptors:
  `lan966x_desc` and `lan969x_desc`.

## Control flow
- `lan966x_clk_probe()` selects the match data, allocates a onecell array, maps the generic-clock register block, and sets the shared `init.ops`.
- For each generic clock index, `lan966x_gck_clk_register()` allocates a `lan966x_gck`, binds the per-index register, and registers it with the common init data whose name is rewritten per iteration.
- Generic clock rate setting writes `(parent_rate / rate) - 1` into the prescaler field; rate determination searches parents and picks the first whose division ratio fits the hardware limit (`<= 255`).
- If a second memory resource exists, `lan966x_gate_clk_register()` registers extra gate clocks using `devm_clk_hw_register_gate()` with a shared spinlock.
- Probe ends by publishing a onecell provider via `devm_of_clk_add_hw_provider()`.

## Dependencies
- Common clock framework, including the generic gate helper.
- MMIO accessors and bitfield helpers.
- OF match-data and platform-driver framework.

## Integration points
- Parent clocks are external firmware-named providers rather than local `clk_hw` references.
- Optional second resource extends the same provider with leaf gates for matrix/USB/RAM clocks depending on SoC.
- One driver supports both LAN966x and LAN969x through match data only.

## Risks
- `set_rate` does not reject parent/rate combinations that produce divider zero or out-of-range results; correctness depends on callers going through `determine_rate`.
- `hw_data->num` is first set to generic count and later expanded only when gate resources exist, so consumers must rely on the final provider state from the probed device.
- The file uses global `base` and global `init`, making multi-instance assumptions fragile even if current hardware only has one clock block.
- There is a duplicated `if (!data)` in probe, indicating the file should be read carefully for small maintenance defects.

## Test/build signals
- Standard module platform driver with OF match table.
- No local tests; build/runtime confidence comes from straightforward registration paths and reuse of common helpers.
