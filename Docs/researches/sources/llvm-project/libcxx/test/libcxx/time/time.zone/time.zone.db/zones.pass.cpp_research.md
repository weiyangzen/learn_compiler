# Research: sources/llvm-project/libcxx/test/libcxx/time/time.zone/time.zone.db/zones.pass.cpp

## Purpose
Exercises libc++'s private IANA `Zone` parser and stored continuation data.

## Important APIs/Data Structures
`reload_tzdb`, `tzdb::zones`, `time_zone::__implementation().__continuations()`, private `tzdb/types_private.h`, `tzdb/tzdb_private.h`, and `tzdb/time_zone_private.h`.

## Control Flow
Malformed zone records are checked for runtime errors. Valid sections check zone names, standard offsets, rules fields as monostate/string/save variants, format strings, UNTIL year/month/day/time/clock parsing, and continuation records.

## Dependencies
Requires private experimental include path, chrono, fstream, string, variant, filesystem helpers, assertion/concat macros, and `test_tzdb.h`.

## Integration Points
Protects parser state that `time_zone::get_info` consumes for transitions and abbreviations.

## Risks
Private layout access makes this test tightly coupled to implementation details. Exact diagnostics and IANA grammar corner cases are brittle but intentional.

## Test/Build Signals
C++20/tzdb required. Passing shows zone grammar validation and continuation storage remain correct.
