# Research: sources/llvm-project/libcxx/test/std/time/time.zone/time.zone.db/time.zone.db.access/locate_zone.pass.cpp

## Purpose
Tests the free function `std::chrono::locate_zone(string_view)` for all loaded zones, all links, and an invalid name.

## Important APIs/Data Structures
Uses `get_tzdb`, `locate_zone`, `time_zone::name`, `tzdb.zones`, `tzdb.links`, and `time_zone_link::target`.

## Control Flow
Helper `test_zone` validates direct zone lookup. `test_link` validates link lookup resolves to the target zone name. `test_exception` expects `std::runtime_error` with libc++'s not-found message. `main` iterates the database and runs all helpers.

## Dependencies
Requires C++20 tzdb support with filesystem/localization. Uses libc++ exception assertion macros and concatenated diagnostics.

## Integration Points
Directly covers public lookup behavior over the sorted tzdb zone/link vectors.

## Risks
The exception message is implementation-specific. The test assumes every link target is present as a zone in the loaded database.

## Test/Build Signals
Passing confirms direct lookup, alias resolution, and invalid-name error handling.
