# Research: sources/llvm-project/libcxx/include/__chrono/convert_to_tm.h

## Purpose

Converts chrono dates, times, durations, clocks, and timezone info into `tm`-like structures for formatting.

## Important APIs and Data Structures

Defines overloads of `std::__convert_to_tm<_Tm>` for calendar dates with weekdays, `sys_time`, `utc_time`, `tai_time`, `gps_time`, and a generic template handling durations, calendar components, `hh_mm_ss`, `sys_info`, `local_info`, and `zoned_time`.

## Control Flow

Time points are floored to days and decomposed into calendar fields and time-of-day. UTC handles leap-second reporting, TAI/GPS apply fixed offsets, local/file clocks route through sys-time representations, and component types fill only the relevant `tm` fields.

## Dependencies

Depends on most chrono calendar/timezone headers, concepts, formatting errors, memory helpers, type traits, `<ctime>`, `<limits>`, and `<cstdint>`.

## Integration Points

Used by chrono formatters and ostream support to normalize heterogeneous chrono values into a common formatting structure.

## Risks

Clock conversion offsets, leap-second `tm_sec` adjustment, `tm_year`/`tm_mon` encodings, and hour overflow in `hh_mm_ss` formatting are high-risk areas. Unsupported clocks intentionally static-assert.

## Test/Build Signals

Tests should cover every supported chrono type, leap seconds, file/local/zoned times, invalid or partial calendar values, GLIBC `tm_zone` behavior, and formatter error paths. These headers are gated heavily by `_LIBCPP_STD_VER`, localization, filesystem, and experimental TZDB macros, so build-matrix coverage matters.
