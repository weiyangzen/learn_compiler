# Research: sources/llvm-project/libcxx/src/experimental/include/tzdb/tzdb_private.h

## Purpose
Declares the private TZDB initialization entry point.

## Important APIs/Data Structures
Declares `chrono::__init_tzdb(tzdb&, __tz::__rules_storage_type&)` inside ABI annotations.

## Control Flow
Callers allocate an empty `tzdb` and rule storage, then pass both to the parser/initializer implemented in `tzdb.cpp`.

## Dependencies
Depends on chrono and `types_private.h`. Direct includes observed in the file include `chrono`, `types_private.h`. Notable gates/macros include `_LIBCPP_BEGIN_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_BEGIN_NAMESPACE_STD`, `_LIBCPP_END_EXPLICIT_ABI_ANNOTATIONS`, `_LIBCPP_END_NAMESPACE_STD`, `_LIBCPP_SRC_INCLUDE_TZDB_TZ_PRIVATE_H`.

## Integration Points
Provides the private interface between `tzdb_list_private.h` and `tzdb.cpp`.

## Risks
Signature changes require coordinated updates across private headers and sources; ABI annotations must match definition.

## Test/Build Signals
TZDB build and lazy-load tests validate the declaration/definition match.
