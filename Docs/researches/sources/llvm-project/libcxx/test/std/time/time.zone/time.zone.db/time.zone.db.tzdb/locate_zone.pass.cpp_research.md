# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.db/time.zone.db.tzdb/locate_zone.pass.cpp

## Purpose
Tests `std::chrono::tzdb::locate_zone(string_view) const`.

## Important APIs/Data Structures
Uses the current `tzdb`, its `zones` and `links`, `time_zone::name`, and `time_zone_link::target`. Invalid lookup is expected to throw `std::runtime_error`.

## Control Flow
`main` iterates direct zones and links through helper functions, then calls `test_exception` for a non-existent zone name.

## Dependencies
Requires C++20 tzdb support with filesystem/localization. Uses libc++ exception validation macros.

## Integration Points
Covers member lookup over the database object itself, parallel to the free `locate_zone` API.

## Risks
Exception wording is implementation-specific. The test assumes every link target is present and canonicalized in the same database.

## Test/Build Signals
Passing confirms member lookup supports direct zones, links, and not-found exceptions.
