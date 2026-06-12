# Research: sources/linux/drivers/clk/actions/owl-reset.c

## Purpose
Implements the Actions Owl reset-controller operations used by SoC clock drivers to expose CMU reset lines alongside clocks.

## Important APIs/Data Structures
- Reset ops: `owl_reset_assert()`, `owl_reset_deassert()`, `owl_reset_reset()`, `owl_reset_status()`.
- Exported `const struct reset_control_ops owl_reset_ops`.

## Control Flow
Assert and deassert look up the selected `owl_reset_map` entry and call `regmap_update_bits()` on the mapped register/bit. `owl_reset_reset()` performs assert, waits `udelay(1)`, and deasserts. `owl_reset_status()` reads the register and inverts the hardware bit sense because the Linux reset API expects `0` for deasserted while the hardware encodes the opposite state.

## Dependencies
- Regmap for register access.
- Reset-controller framework types.
- Delay helper `udelay`.

## Integration Points
- Registered by the SoC probe functions in `owl-s500.c`, `owl-s700.c`, and `owl-s900.c`.
- Uses the reset tables stored in `struct owl_clk_desc`.
- Complements the shared clock provider so consumers can acquire both clocks and resets from the same CMU node.

## Risks
- `owl_reset_reset()` ignores the return values from assert/deassert, so failures are lost.
- The status inversion is hardware-specific; a future SoC with different polarity would need separate ops or table metadata.
- Reset pulse width is hardcoded to 1 microsecond.

## Test/Build Signals
- Build signal is successful registration of `owl_reset_ops` into the SoC driver probe paths.
- Runtime signals include reset-controller registration success and correct consumer-visible reset polarity.
