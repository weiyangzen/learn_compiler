# Research: sources/linux/drivers/clk/mmp/clk-frac.c

## Purpose
- Implements MMP factor clocks, an M/N-style fractional synthesizer clock backed by one register and a software rate table.

## Important APIs/Data Structures
- `struct mmp_clk_factor` stores the MMIO base, bit masks, fraction table, and optional spinlock.
- `struct mmp_clk_factor_masks` defines numerator, denominator, factor, enable, and shift layout.
- `mmp_clk_register_factor()` allocates the clock object and registers it with custom `clk_ops`.

## Control Flow
- `clk_factor_determine_rate()` scans the fraction table, computes each achievable rate from the requested parent rate, and picks the closest non-overshooting/nearest entry.
- `clk_factor_recalc_rate()` reads numerator and denominator fields from hardware and reconstructs the output rate.
- `clk_factor_set_rate()` chooses the best table entry for the requested rate and writes numerator and denominator fields under the optional lock.
- `clk_factor_init()` validates the hardware encoding against the software table and repairs invalid or disabled state by programming the first table entry and enable bit.

## Dependencies
- Relies on `clk.h` for shared MMP clock definitions and `struct u32_fract`.
- Uses `clk-provider`, MMIO accessors, and optional IRQ-safe spinlocking.

## Integration Points
- Called by SoC setup files such as the MMP/PXA clock initializers to construct UART or I2S PLL-derived clocks.

## Risks
- Rate selection quality depends entirely on the caller-provided `ftbl`; missing entries silently limit achievable rates.
- Division by zero is guarded only on readback; malformed masks or tables can still produce unusable programming.

## Test/Build Signals
- Build signal: no init/driver entry point; it is a reusable helper linked into MMP clock drivers.
- Runtime signal: invalid configuration logs `"must pass a clk_factor_mask"` or returns `-ENOMEM`/`-EINVAL`.
