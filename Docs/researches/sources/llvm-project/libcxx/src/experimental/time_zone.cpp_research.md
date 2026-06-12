# Research: sources/llvm-project/libcxx/src/experimental/time_zone.cpp

## Purpose
Implements time-zone lookup and conversion logic over parsed TZDB data.

## Important APIs/Data Structures
Defines private `sys_info` calculation helpers, `time_zone::__create`, `time_zone::__name`, `time_zone::get_info(sys_time)`, `time_zone::get_info(local_time)`, and formatter support for `sys_info`.

## Control Flow
The code converts rule continuations into transition intervals, applies fixed or named rules, merges adjacent intervals where possible, and classifies local times as unique, ambiguous, or nonexistent.

## Dependencies
Depends on chrono, ranges/algorithm/numeric/map/expected, private TZDB headers, assertions, and print/format support. Direct includes observed in the file include `__config`, `algorithm`, `cctype`, `chrono`, `expected`, `map`, `numeric`, `ranges`, `include/tzdb/time_zone_private.h`, `include/tzdb/tzdb_list_private.h`. Notable gates/macros include `_LIBCPP_ASSERT_ARGUMENT_WITHIN_DOMAIN`, `_LIBCPP_ASSERT_NON_NULL`, `_LIBCPP_AVAILABILITY_TZDB`, `_LIBCPP_BEGIN_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_BEGIN_NAMESPACE_STD`, `_LIBCPP_COMPILER_GCC`, `_LIBCPP_END_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_END_NAMESPACE_STD`, `_LIBCPP_EXPORTED_FROM_ABI`.

## Integration Points
Consumes the structures produced by `tzdb.cpp` and provides public `time_zone` behavior used by zoned_time and current-zone APIs.

## Risks
DST transition math is subtle around wall/standard/UTC clocks, end boundaries, negative offsets, and ambiguous gaps/overlaps.

## Test/Build Signals
TZDB transition tests, local_info/sys_info tests, and format tests validate this implementation.
