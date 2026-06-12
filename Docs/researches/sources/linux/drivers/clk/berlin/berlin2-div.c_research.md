# Research: sources/linux/drivers/clk/berlin/berlin2-div.c

## Purpose
Implements Berlin2 divider cells that combine optional gate, mux, divider, bypass, and fixed divide-by-3 behavior into a composite clock. It adapts the SoC’s nonstandard divider block into generic CCF operations.

## Important APIs/Data Structures
- `struct berlin2_div` holds the mapped base, copied `berlin2_div_map`, and optional spinlock.
- `berlin2_div_*` mux/gate/rate helpers.
- Static `clk_div[]` table mapping encoded divider values to divisors.
- Exported factory `berlin2_div_register()`.

## Control Flow
`berlin2_div_register()` copies the init-time mapping, chooses whether mux and gate ops are present based on `div_flags`, and registers a composite clock. Runtime parent changes flip the PLL bypass bit and optionally rewrite the PLL select field. Recalc reads the divider-switch and divide-by-3 switch bits: divide-by-3 dominates, bypass returns divisor 1, otherwise the encoded divider field is translated through `clk_div[]`. Gate ops simply read or toggle the enable bit under the optional spinlock.

## Dependencies
- `berlin2-div.h` for mapping metadata.
- CCF composite registration helpers.
- MMIO and optional spinlock serialization provided by SoC glue.

## Integration Points
- Used by `bg2.c` and `bg2q.c` to instantiate most leaf functional clocks.
- Bridges per-SoC static `berlin2_div_map` tables into reusable CCF registration.

## Risks
- The driver only implements recalc, not rate setting; consumers must treat these clocks as effectively read-only/divider-decoded.
- `clk_div[]` reserves some encoded values as `1`, so unexpected hardware encodings may look valid but semantically wrong.
- Like other Berlin helpers, allocation is unmanaged and cleanup is not modeled.

## Test/Build Signals
- No tests are included.
- Build signal is successful composite-clock registration and linkage from SoC setup files.
- Runtime signal is correct parent/duty decode when leaf clocks are queried or enabled.
