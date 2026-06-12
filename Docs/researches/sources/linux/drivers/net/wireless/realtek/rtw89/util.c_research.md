# Research: sources/linux/drivers/net/wireless/realtek/rtw89/util.c

## Purpose
This file provides shared numeric and formatting utilities for rtw89. Its main role is converting between linear power values and dBm values, including quarter-dBm fixed-point units used by TAS/SAR code.

## Important APIs/Data Structures
The exported APIs are `rtw89_linear_to_db_quarter()`, `rtw89_linear_to_db()`, `rtw89_db_quarter_to_linear()`, `rtw89_db_to_linear()`, and `rtw89_might_trailing_ellipsis()`. The main data structure is the large `db_invert_table[]`, a monotonic lookup table in millionth-scaled linear units. Constants define quarter-dBm factor, supported minimum and maximum dBm, and lookup offset.

## Control Flow
`rtw89_linear_to_db_quarter()` performs a binary search in `db_invert_table[]`, clamps out-of-range values, and returns the nearest quarter-dBm index adjusted by offset. `rtw89_linear_to_db()` converts that result to whole dBm by shifting. `rtw89_db_quarter_to_linear()` clamps the input quarter-dBm value and indexes the table. `rtw89_db_to_linear()` shifts whole dBm into quarter-dBm before lookup. `rtw89_might_trailing_ellipsis()` overwrites the tail of a full string buffer with `...` when the formatted output appears truncated and the buffer is large enough.

## Dependencies
The file depends on `util.h`, kernel clamp and array-size helpers, and exported-symbol support. SAR/TAS code depends on these conversions for rolling averages and thresholds.

## Integration Points
TAS uses dBm-to-linear and linear-to-quarter-dBm conversions to maintain transmit-power history. Other diagnostic paths can call the ellipsis helper after `scnprintf`-style formatting into fixed buffers.

## Risks
The conversion table is large and fixed; any change to min/max/factor must keep the table offset and range coherent. The table stores scaled linear values in `u64`, so callers must understand that the return unit is not raw milliwatts. The ellipsis helper assumes `used` excludes the null terminator, matching kernel formatting conventions.

## Test/Build Signals
Build signals are exported-symbol resolution and table index type correctness. Runtime sanity checks include monotonic conversions, clamping at -41.25 dBm and 96 dBm, stable TAS decisions, and formatted diagnostic strings ending with `...` only when truncated.
