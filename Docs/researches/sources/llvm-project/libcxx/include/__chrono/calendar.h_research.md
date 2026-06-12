# Research: sources/llvm-project/libcxx/include/__chrono/calendar.h

## Purpose

Defines basic C++20 calendar support tags and aliases for local time.

## Important APIs and Data Structures

Provides `chrono::local_t`, `local_time<_Duration>`, `local_seconds`, `local_days`, `last_spec`, and inline constant `last`.

## Control Flow

No runtime control flow; the header introduces tag types and aliases when C++20 chrono calendar support is enabled.

## Dependencies

Depends on `duration`, `time_point`, and config.

## Integration Points

Used by month/day composition headers, local-time APIs, timezone support, formatting, and exception messages.

## Risks

The aliases must remain consistent with `time_point<local_t, Duration>` because downstream overload resolution and formatting depend on the clock tag.

## Test/Build Signals

Compile tests should check C++20 availability, local time aliases, `last` calendar expressions, and absence in older language modes. These headers are gated heavily by `_LIBCPP_STD_VER`, localization, filesystem, and experimental TZDB macros, so build-matrix coverage matters.
