# Research: sources/llvm-project/libcxx/test/libcxx/time/time.zone/time.zone.db/time.zone.db.tzdb/locate_zone.pass.cpp

## Purpose
Tests `tzdb::locate_zone` for direct zones, one-level links, and invalid link-to-link resolution.

## Important APIs/Data Structures
`std::chrono::tzdb::locate_zone`, `time_zone::name`, `reload_tzdb`, `time_zone_link`, and runtime exception validation helpers.

## Control Flow
A fake database defines one zone, a link to it, and a link to that link. The test verifies direct and linked lookups return the real zone, then expects `runtime_error` for the link-to-link lookup.

## Dependencies
Uses chrono, fstream, string_view, filesystem helpers, `test_macros.h`, assertion macros, concat macros, and `test_tzdb.h`.

## Integration Points
Validates alias resolution behavior used by public `std::chrono::locate_zone` and tzdb member lookup.

## Risks
The rejection of link-to-link is an implementation contract tested through exact error text.

## Test/Build Signals
Requires C++20 and tzdb. Passing means lookup and one-level link resolution are correct.
