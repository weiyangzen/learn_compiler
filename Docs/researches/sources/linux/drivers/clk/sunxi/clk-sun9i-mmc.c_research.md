# Research: sources/linux/drivers/clk/sunxi/clk-sun9i-mmc.c

## Purpose
Exposes per-slot MMC configuration gate clocks and matching reset controls for A80. The register block is treated as a sequence of fixed-width words, each containing one clock gate bit and one reset bit.

## Important APIs/data structures
- `struct sun9i_mmc_clk_data`: owns lock, mapped registers, parent clock, parent reset, onecell clocks, and a reset-controller device.
- Reset ops:
  - `sun9i_mmc_reset_assert()`
  - `sun9i_mmc_reset_deassert()`
  - `sun9i_mmc_reset_reset()`
- `sun9i_a80_mmc_config_clk_probe()`: main setup path.

## Control flow
Probe allocates state, maps the register resource, derives the number of clock/reset pairs from resource size divided by word width, allocates a onecell clock array, obtains the upstream parent clock and reset control, deasserts the outer reset, then registers one gate clock per word using bit 16 in each slot. After publishing the clock provider, it initializes and registers a reset controller whose callbacks temporarily enable the parent clock, modify bit 18 in the selected word, and then disable the parent clock again.

## Dependencies
- Platform driver infrastructure.
- CCF gate registration.
- Linux reset-controller framework and upstream reset/clock handles.

## Integration points
- Compatible string: `allwinner,sun9i-a80-mmc-config-clk`.
- Consumers can request both clocks and resets from the same DT node.
- Outer reset must be available and deasserted before child gate/reset operations work.

## Risks
- Clock and reset callbacks assume the register block is densely packed in four-byte words; mismatched resource sizing would mis-enumerate channels.
- Failure after some clocks are registered requires explicit cleanup and outer-reset reassertion.
- Reset operations call `clk_prepare_enable()` without checking its return value, so parent-clock enable failure would be silent.

## Test/build signals
- Built as a builtin platform driver with suppressed bind attributes.
- Expected runtime signals are visible MMC config clocks plus functioning reset lines.
- No selftests; probe success and working MMC host initialization are the practical indicators.
