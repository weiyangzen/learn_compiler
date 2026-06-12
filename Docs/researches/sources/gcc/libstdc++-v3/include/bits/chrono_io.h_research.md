# Research: sources/gcc/libstdc++-v3/include/bits/chrono_io.h

## Purpose
`bits/chrono_io.h` supplies libstdc++'s C++20 chrono I/O layer: stream insertion for durations and calendar/time-zone types, `std::formatter` specializations for chrono objects, `from_stream` parsers, and `parse(...)` manipulators that let chrono parsing participate in iostream extraction.

## Important APIs/Data Structures
- `operator<<` overloads cover `duration`, calendar field types (`day`, `month`, `year`, `weekday`, etc.), `hh_mm_ss`, `sys_info`, `local_info`, `zoned_time`, `sys_days`, `local_days`, and multiple chrono time-point families.
- `chrono::local_time_format` returns `__detail::__local_time_fmt`, an internal wrapper that attaches abbreviation/offset metadata to a `local_time` for formatting.
- `__format::_ChronoParts` is a bitmask describing which semantic fields a formatter/parser has or needs: date, time, zone, epoch units, subseconds, weekday, and more.
- `_ChronoData<_CharT>` is the central formatting scratch structure. It stores decomposed epoch/local time pieces, calendar fields, timezone info, and erased format arguments for unit/subsecond formatting.
- `__formatter_chrono<_CharT>` parses chrono format specs and drives final formatting; `__formatter_duration<_CharT>` adds duration/time-point specific handling such as subseconds and unit suffixes.
- `formatter<chrono::...>` specializations map nearly every chrono type onto the generic formatter machinery.
- `__detail::_Parser<_Duration>` is the main extraction engine for `from_stream`; it accumulates parsed components such as `_M_time`, `_M_sys_days`, `_M_ymd`, `_M_wd`, and leap-second state.
- `parse(...)` overloads return a `_Parse` proxy whose `operator>>` dispatches to the relevant `from_stream` customization point.

## Control Flow
- Stream insertion for `duration` first renders the count through a temporary `basic_ostringstream`, then appends a unit suffix selected by `__detail::__units_suffix` or a ratio-based fallback like `"[num/den]s"`.
- Formatter parsing starts in `__formatter_chrono::_M_parse`, which processes fill/alignment/width/precision/locale flags, then validates chrono conversion specifiers against `_ChronoParts` so unsupported fields fail early.
- Type-specific formatter specializations choose a default `_ChronoSpec`, populate `_ChronoData` from the input object, and eventually route through the common formatting backend. Time-point formatting decomposes into local days, `hh_mm_ss`, `year_month_day`, weekday, zone abbreviation, and offset as needed.
- `__formatter_duration` has a negative-duration path that avoids UB for the most negative integral value by converting to the matching unsigned representation before formatting.
- Parsing flows through `from_stream`, which constructs `__detail::_Parser_t<T>` with the required `_ChronoParts`, invokes the parser on the stream, and rounds the parsed `_M_time`/time point into the destination type using `__detail::__round`.
- `_Parser::operator()` is a manual format-string interpreter. It scans the format string, uses locale facets (`time_get`, `__timepunct`, `numpunct`) where possible, falls back to custom numeric parsing for chrono-specific cases, records raw fields, then does a deferred resolution pass to synthesize `year_month_day`, `sys_days`, weekday, and time-of-day only if the requested target actually needs them.
- After the raw parse, `_Parser` resolves ambiguous inputs such as `%C`+`%y`, ISO week dates, week-number plus weekday, day-of-year, 12-hour plus `%p`, timezone offsets/abbreviations, and leap seconds before writing the final object or failing the stream.

## Dependencies
- Standard headers: `<sstream>`, `<format>`, `<charconv>`, and `<stdexcept>`.
- Internal headers: `bits/streambuf_iterator.h` and `bits/unique_ptr.h`.
- It depends directly on chrono core types from `bits/chrono.h`, on `<format>` internal machinery (`std::__format::*`), and on locale/time facets for localized formatting and parsing.

## Integration Points
- This file is the bridge between `<chrono>` objects and both iostreams and `std::format`.
- Time-zone aware formatting integrates with `zoned_time`, `sys_info`, `local_info`, `time_zone`, and leap-second utilities exposed elsewhere in libstdc++ chrono/tzdb support.
- Generic formatting infrastructure depends on these formatter specializations so chrono values work transparently with `std::format`, `format_to`, and `vformat`.
- Parsing intentionally uses `from_stream` as a customization point; user-defined parsable types can participate in `chrono::parse` if they expose a compatible overload.

## Risks
- The header is large and behavior-dense; formatting and parsing semantics are split across several internal helpers, so regressions can appear in locale handling, week-date math, or spec validation rather than in public overload signatures.
- Parser error handling is intentionally selective: invalid fields that are not needed for the requested target can be ignored. That matches the implementation comments but can surprise tests expecting strict validation of all consumed tokens.
- Leap-second, ISO-week, and timezone-offset handling involve nontrivial reconstruction logic and are obvious bug hotspots.
- Formatter support for custom rep types depends on those reps also being formattable and, for floating-like custom reps, on supporting precision-compatible formatting.
- The file contains libstdc++ extensions such as `%\0` for weekday index handling and nuanced default-spec behavior for streaming-compatible outputs, so portability assumptions against other standard libraries are risky.

## Test/Build Signals
- The entire header is gated by `__cplusplus >= 202002L`; this is pure C++20 chrono I/O/format support.
- Presence of `formatter<chrono::...>` specializations, `enable_nonlocking_formatter_optimization`, and `requires` clauses signal compile-time coverage should include concept satisfaction and formatting availability.
- Locale-dependent parsing/formatting paths rely on `time_get`, `__timepunct`, and `numpunct`, so locale regression tests matter as much as plain ASCII parsing.
- Multiple in-file defect references (`4118`, `4124`, `3956`) indicate existing standards conformance adjustments; those areas are strong regression targets.
