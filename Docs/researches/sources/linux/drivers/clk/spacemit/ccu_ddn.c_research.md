# Research: sources/linux/drivers/clk/spacemit/ccu_ddn.c

## Purpose
This file implements the SpacemiT DDN clock type, an M/N-style divider with an additional fixed prescaling factor described in the header comments. It supplies the `clk_ops` needed for runtime rate selection, rate recomputation, and hardware programming.

## Important APIs/Data Structures
The key exported object is `spacemit_ccu_ddn_ops`. The implementation operates on `struct ccu_ddn`, especially its numerator and denominator masks, shifts, and `pre_div`, and uses `rational_best_approximation()` to convert requested rates into register values.

## Control Flow
`ccu_ddn_determine_rate()` computes the best numerator/denominator pair against the current parent rate, `ccu_ddn_recalc_rate()` reads the programmed fields from the control register and reconstructs the effective output rate, and `ccu_ddn_set_rate()` repeats the approximation and writes the chosen fields through `ccu_update()`. The actual arithmetic is centralized in `ccu_ddn_calc_rate()` and `ccu_ddn_calc_best_rate()`.

## Dependencies
The file depends on `ccu_ddn.h`, `ccu_common.h`, Linux clock-provider interfaces, and the kernel rational-approximation helper. It relies on regmap access through `ccu_read()` and `ccu_update()`.

## Integration Points
SoC topology files such as `ccu-k1.c` and `ccu-k3.c` instantiate DDN clocks with `CCU_DDN_DEFINE` for slow UART and I2S system-clock paths. Those clocks are then exposed through the normal OF clock-provider path.

## Risks
The implementation assumes the encoded numerator and denominator are valid nonzero values; if hardware exposes zero, recomputation can collapse to zero or divide unexpectedly. Since rate search is bounded only by the declared masks and parent rate, misdeclared field widths in a macro instantiation would produce valid-looking but incorrect clocks.

## Test/Build Signals
This file exports `spacemit_ccu_ddn_ops` in `CLK_SPACEMIT`. Runtime confidence comes from requested rates settling on expected parent-relative values and from DDN-backed peripherals, especially UART and audio clocks, working without rate mismatch symptoms.
