# Research: sources/linux/drivers/clk/sunxi/clk-sun6i-apb0-gates.c

## Purpose
Registers a bank of APB0 gate clocks for Allwinner A31/A23-family SoCs. The file turns a single MMIO register plus a DT-described output name list into a `clk_onecell_data` provider.

## Important APIs/data structures
- `struct gates_data`: bitmap of valid gate bit positions.
- `sun6i_a31_apb0_gates` and `sun8i_a23_apb0_gates`: SoC-specific masks.
- `sun6i_a31_apb0_gates_clk_probe()`: sole probe path.
- `clk_register_gate()`: creates each individual gate clock.

## Control flow
The builtin platform driver matches compatible strings and enters `sun6i_a31_apb0_gates_clk_probe()`. Probe fetches match data, ioremaps the gate register, resolves the single parent clock name, allocates a onecell clock array sized from the highest set bit in the mask, then iterates `for_each_set_bit()` over the SoC mask. For each set bit it reads the next `clock-output-names` entry and registers a gate clock at that bit position. Finally it publishes the onecell provider with `of_clk_add_provider()`.

## Dependencies
- Platform bus and OF matching.
- CCF gate registration helpers.
- Bit operations such as `find_last_bit()` and `for_each_set_bit()`.

## Integration points
- Compatible strings:
  - `allwinner,sun6i-a31-apb0-gates-clk`
  - `allwinner,sun8i-a23-apb0-gates-clk`
- Exposes sparse clock IDs where array indices match hardware bit numbers, not dense output ordering.

## Risks
- `WARN_ON(IS_ERR(...))` logs gate registration failures but probe still continues, so consumers may see partially populated providers.
- The code does not unwind already-registered clocks if `of_clk_add_provider()` fails.
- Output-name indexing is separate from hardware bit indexing; malformed DT can silently desynchronize names and bits.

## Test/build signals
- Built as a builtin platform driver via `builtin_platform_driver`.
- Success is indicated by probe completion and populated APB0 gate clocks in the OF clock provider.
- No selftests; DT correctness and gate visibility in `/sys/kernel/debug/clk` are the practical signals.
