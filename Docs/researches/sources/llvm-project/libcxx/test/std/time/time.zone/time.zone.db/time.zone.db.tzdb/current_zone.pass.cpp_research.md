# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.db/time.zone.db.tzdb/current_zone.pass.cpp

## Purpose
Tests the member function `std::chrono::tzdb::current_zone() const`.

## Important APIs/Data Structures
Uses `get_tzdb().current_zone`, `get_tzdb`, `time_zone::name`, `tzdb.zones`, and `tzdb.links`. Provides the same platform-specific `set_tz` helper as the free-function current-zone test.

## Control Flow
`main` checks the initial current zone is valid, sets invalid `TZ` and expects the same zone pointer, then iterates all zones and links, setting `TZ` and validating member lookup resolution.

## Dependencies
Requires C++20 tzdb support with filesystem/localization. Includes chrono, cassert, string_view, environment APIs, and libc++ diagnostic helpers.

## Integration Points
Validates that the database object's member lookup path matches free-function current-zone behavior.

## Risks
Process-global `TZ` mutation and caching behavior can be platform-sensitive. Invalid fallback behavior is tied to libc++ implementation details.

## Test/Build Signals
Passing confirms `tzdb::current_zone()` resolves environment-selected zones and aliases correctly.
