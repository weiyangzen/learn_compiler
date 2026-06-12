# Research: sources/llvm-project/libcxx/test/libcxx/time/time.zone/time.zone.db/links.pass.cpp

## Purpose
Tests internal parsing of IANA `Link` records into `tzdb::links`.

## Important APIs/Data Structures
`std::chrono::reload_tzdb`, `time_zone_link::name`, `time_zone_link::target`, and fake `tzdata.zi` input.

## Control Flow
Malformed `L` records are checked for exact runtime errors. Valid records using varied case spellings are parsed, sorted by link name, and compared for name/target pairs.

## Dependencies
Uses chrono, fstream, filesystem test helpers, assertion macros, concat macros, and `test_tzdb.h`.

## Integration Points
Validates link parsing used by timezone lookup and alias resolution.

## Risks
The test is parser-diagnostic sensitive and intentionally covers internal behavior outside the public tzdb interface.

## Test/Build Signals
Unsupported before C++20 and without tzdb support. Passing means link grammar, case-insensitive keyword handling, and sorting are intact.
