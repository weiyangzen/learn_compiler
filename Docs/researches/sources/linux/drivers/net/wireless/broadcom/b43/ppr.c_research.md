# Research: sources/linux/drivers/net/wireless/broadcom/b43/ppr.c

## Purpose

`ppr.c` implements b43 Power Per Rate management. It provides small helpers to clear, offset, clamp, inspect, and populate per-rate transmit power limits. The main data source is SPROM board data, split by band and rate family.

All power values are represented in qdbm/Q5.2 units through `struct b43_ppr` from `ppr.h`.

## Important APIs/Data Structures

- `ppr_for_each_entry()` iterates over the flat `__all_rates` representation of `struct b43_ppr`.
- `b43_ppr_clear()` zeroes the full PPR object and asserts at compile time that the flat byte array matches the structure size.
- `b43_ppr_add()` applies a signed delta to every rate and clamps each result to `[0, 127]`.
- `b43_ppr_apply_max()` caps every rate at a supplied maximum.
- `b43_ppr_apply_min()` raises every rate to at least a supplied minimum.
- `b43_ppr_get_max()` returns the maximum value across all rates.
- `b43_ppr_load_max_from_sprom()` fills the rate table from SPROM maximum power and power-offset fields for 2 GHz, 5 GHz low, 5 GHz mid, or 5 GHz high bands.

## Control Flow

Simple transforms:

1. Most helpers iterate all `B43_PPR_RATES_NUM` entries through the flat union member.
2. They mutate or inspect each byte independently with kernel `min()`, `max()`, or `clamp_val()`.

SPROM load:

1. `b43_ppr_load_max_from_sprom()` chooses max power, OFDM offset field, MCS offset array, and extra CDD/STBC offsets based on `enum b43_band`.
2. For 2 GHz only, it fills four CCK rates from `cck2gpo`.
3. It fills eight OFDM rates from the selected OFDM power-offset field.
4. It derives MCS 20 SISO rates from selected OFDM rates.
5. It fills MCS 20 CDD rates from the first two selected MCS offset words and optionally subtracts the extra CDD offset for N-PHY revision 3 or later.
6. It derives OFDM 20 CDD rates from the MCS CDD table.
7. It fills MCS 20 STBC rates similarly and optionally subtracts the extra STBC offset for N-PHY revision 3 or later.
8. It fills MCS 20 SDM rates from the third and fourth MCS offset words.
9. Unknown bands warn once and return `false`; valid bands return `true`.

## Dependencies

- Includes `ppr.h` for the PPR structure and API declarations.
- Includes `b43.h` for `struct b43_wldev`, `enum b43_band`, PHY type/revision fields, and SPROM access through `dev->dev->bus_sprom`.
- Uses kernel helpers/macros including `memset()`, `BUILD_BUG_ON()`, `clamp_val()`, `min()`, `max()`, and `WARN_ON_ONCE()`.
- Depends on `struct ssb_sprom` fields such as `core_pwr_info`, `cck2gpo`, OFDM power-offset words, MCS power-offset arrays, `cddpo`, and `stbcpo`.

## Integration Points

- N-PHY state embeds `struct b43_ppr tx_pwr_max_ppr`, and N-PHY TX power recalculation can use these helpers to derive regulatory or board-limited rate powers.
- SPROM parsing ties the rate table to board-specific calibration and power-limit data.
- Higher-level TX power code can combine clear/add/min/max operations after loading board maxima.

## Risks

- SPROM offset subtraction is performed on `u8` destinations. If an offset exceeds `maxpwr`, assignment can wrap before later clamping unless callers constrain input data or apply follow-up bounds.
- `b43_ppr_add()` clamps after adding `diff`, but the expression starts from an unsigned byte; large negative or positive deltas rely on integer promotion behaving as expected.
- Band selection must match the active channel range. Loading low/mid/high 5 GHz data for the wrong channel would produce incorrect per-rate power limits.
- The extra CDD/STBC offset path is conditional on N-PHY revision 3+, so revision checks in callers must be consistent with hardware capabilities.

## Test/Build Signals

- `b43_ppr_clear()` includes a compile-time layout assertion that catches mismatches between `struct b43_ppr_rates` and `B43_PPR_RATES_NUM`.
- Useful functional tests would seed representative SPROM data and verify CCK, OFDM, MCS SISO, CDD, STBC, and SDM tables for each supported band, including N-PHY revision below and above 3.
- Hardware-level signals include sane TX power limits after channel changes and absence of unexpected power clipping or over-limit behavior.
