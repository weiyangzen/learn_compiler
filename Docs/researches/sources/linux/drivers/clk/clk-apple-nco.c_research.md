# Research: sources/linux/drivers/clk/clk-apple-nco.c

## Purpose
Implements Apple SoC NCO clocks, modeling a numerically controlled oscillator block whose divisor encoding uses both a phase accumulator and an LFSR-based coarse-divisor representation.

## Important APIs/Data Structures
- `struct applnco_tables` stores forward/inverse LFSR translation tables.
- `struct applnco_channel` holds per-channel base, table pointer, lock, and `clk_hw`.
- Core helpers: `applnco_compute_tables()`, `applnco_div_translate()`, `applnco_set_rate()`, `applnco_recalc_rate()`.
- Driver entry `applnco_probe()` and `applnco_ops`.

## Control Flow
Probe maps the shared resource, derives the number of channels from resource size and channel stride, allocates one `clk_hw` per channel, computes the LFSR translation tables once, registers each channel clock, and exports a onecell provider. Runtime `set_rate()` computes an integer divisor and two increment values, translates the divisor into the LFSR-backed register format, disables the channel under a spinlock, programs `REG_DIV`, `REG_INC1`, `REG_INC2`, and `REG_ACCINIT`, then restores enable if needed. `recalc_rate()` inverts the divisor encoding and reconstructs the output rate from the saved divider and increment registers.

## Dependencies
- CCF, platform driver, OF provider, MMIO, bitfield helpers, and 64-bit math.
- No external helper layer; the algorithm is self-contained.

## Integration Points
- Compatible strings `apple,t8103-nco` and `apple,nco`.
- Exposes one clock per hardware channel under names derived from the DT node name plus the channel index.

## Risks
- Comments explicitly describe the theory of operation as postulated, which means the mathematical model may be incomplete for undocumented edge cases.
- `set_rate()` uses integer formulas without extra rounding control and rejects divisors outside the encoded LFSR range.
- `recalc_rate()` returns `0` for several accumulator edge cases rather than attempting recovery.

## Test/Build Signals
- Built as a module platform driver.
- No test coverage is present.
- Runtime signals are successful onecell registration and stable recalc/set-rate behavior across channels.
