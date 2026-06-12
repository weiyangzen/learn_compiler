# Research: sources/linux/drivers/clk/versatile/icst.c

## Purpose
This file provides the pure math helpers for ICST307/ICST525 programmable oscillators: converting between hardware divider fields and output frequency.

## Important APIs/Data Structures
- `icst307_s2div[]`, `icst525_s2div[]`, `icst307_idx2s[]`, and `icst525_idx2s[]` encode chip-specific divider tables.
- `icst_hz()` converts a `struct icst_vco` triplet into an output frequency.
- `icst_hz_to_vco()` searches for the closest hardware settings that realize a requested frequency.

## Control Flow
- `icst_hz_to_vco()` first chooses an output divider `s` that keeps VCO output within the device limits.
- It then scans allowed reference divisors `rd`, derives the best `vd`, and tracks the setting with the smallest frequency error.
- Exported symbols are consumed by the common clock wrapper and by board code.

## Dependencies
- Depends on `asm/div64.h` for 64-bit division and the data structure definitions from `icst.h`.

## Integration Points
- Used directly by `clk-icst.c` to implement `recalc_rate`, `determine_rate`, and `set_rate`.

## Risks
- The search is brute-force and assumes the parameter bounds supplied by callers are correct.
- If no valid VCO range exists, the returned struct is seeded from maximum values rather than flagged explicitly.

## Test/Build Signals
- Build success requires no platform support beyond the math helpers.
- Runtime correctness is reflected indirectly through accurate ICST clock rate selection in `clk-icst.c`.
