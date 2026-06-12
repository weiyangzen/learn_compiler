# Research: sources/linux/drivers/clk/sunxi-ng/ccu_frac.h

## Purpose
This header defines the metadata structure for fractional PLL support and declares the helper API implemented in `ccu_frac.c`.

## Important APIs/Data Structures
- `struct ccu_frac_internal` stores enable/select bit masks and the two supported fractional rates.
- `_SUNXI_CCU_FRAC(...)` is the initializer macro used inside PLL declarations.
- Declares helper functions to query mode state, enable/disable it, test supported rates, read the active rate, and program a rate.

## Control Flow
- No runtime flow here.
- The structure is embedded in `struct ccu_nm` instances that delegate fractional handling to `ccu_frac.c`.

## Dependencies
- Linux clock-provider APIs.
- Local `ccu_common.h`.

## Integration Points
- Included by `ccu_nm.h` and therefore by SoC PLL declarations using fractional mode.

## Risks
- The API shape makes the two-rate limitation explicit, but macro call sites can still obscure that limitation during review.

## Test/Build Signals
- Build signal is successful use in `ccu_nm` macro expansions and helper calls from `ccu_nm.c`.
- Runtime signal is indirect through correct fractional PLL behavior.
