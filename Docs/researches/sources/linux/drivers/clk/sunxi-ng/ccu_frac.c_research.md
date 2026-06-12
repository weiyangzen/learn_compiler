# Research: sources/linux/drivers/clk/sunxi-ng/ccu_frac.c

## Purpose
This file provides helper routines for fractional-mode PLL support in the SUNXI CCU framework. It does not register clocks itself; it services `ccu_nm`-style PLLs that can switch to predefined fractional outputs.

## Important APIs/Data Structures
- `ccu_frac_helper_is_enabled()`, `enable()`, and `disable()` manage the fractional enable/select bits.
- `ccu_frac_helper_has_rate()` checks whether a requested rate matches one of the two supported fractional outputs.
- `ccu_frac_helper_read_rate()` returns `rate0` or `rate1` based on the hardware select bit.
- `ccu_frac_helper_set_rate()` programs the selector bit for one of the supported rates.

## Control Flow
- Helpers first check `CCU_FEATURE_FRACTIONAL`; unsupported clocks are treated as non-fractional.
- Enable/disable operations update bits under the shared spinlock.
- `set_rate()` accepts only the predefined fractional rates; other values return `-EINVAL`.

## Dependencies
- Linux MMIO and spinlock usage.
- Local `ccu_frac.h` definitions.

## Integration Points
- Consumed by `ccu_nm.c` in both `recalc_rate()` and `set_rate()`.
- Macro-generated `struct ccu_nm` objects provide the fractional bit layout and supported rates.

## Risks
- Fractional mode only supports two baked-in target rates; callers may assume broader fractional coverage than the helper actually provides.
- `set_rate()` does not wait for a hardware lock itself; callers must handle any required settling.

## Test/Build Signals
- Build signal is exported helper symbols in namespace `SUNXI_CCU`.
- Runtime signal is correct recognition and programming of fractional PLL rates on clocks that advertise the feature.
