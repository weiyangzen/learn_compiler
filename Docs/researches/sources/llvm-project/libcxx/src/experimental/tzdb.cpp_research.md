# Research: sources/llvm-project/libcxx/src/experimental/tzdb.cpp

## Purpose
Parses IANA time-zone database files, initializes `tzdb`, and implements current/reload/remote TZDB entry points.

## Important APIs/Data Structures
Private parsers for strings, integers, days, months, years, rules, zones, links, leap seconds; exported chrono functions `get_tzdb`, `get_tzdb_list`, `reload_tzdb`, `remote_version`, and `tzdb::__current_zone`.

## Control Flow
Initialization locates the TZDB directory, parses the `tzdata.zi` version, rules, zones, links, and leap seconds, sorts data, then current-zone lookup uses platform-specific mechanisms or POSIX files/environment.

## Dependencies
Depends on filesystem, fstream, chrono, algorithm/ranges, private TZDB headers, and platform macros including `_WIN32`. Direct includes observed in the file include `__assert`, `algorithm`, `cctype`, `chrono`, `filesystem`, `fstream`, `stdexcept`, `string`, `string_view`, `vector`. Notable gates/macros include `_LIBCPP_ASSERT_INTERNAL`, `_LIBCPP_AVAILABILITY_TZDB`, `_LIBCPP_BEGIN_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_BEGIN_NAMESPACE_STD`, `_LIBCPP_CLANG_DIAGNOSTIC_IGNORED`, `_LIBCPP_DIAGNOSTIC_POP`, `_LIBCPP_DIAGNOSTIC_PUSH`, `_LIBCPP_END_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_END_NAMESPACE_STD`, `_LIBCPP_EXPORTED_FROM_ABI`.

## Integration Points
This is the loader feeding `tzdb_list_private.h` storage and `time_zone.cpp` query logic.

## Risks
Parser assumptions must match IANA file grammar; current-zone discovery is platform-dependent; filesystem errors and missing databases become runtime failures.

## Test/Build Signals
TZDB parsing tests, timezone database availability tests, and platform current-zone tests validate it.
