# Research: sources/llvm-project/libcxx/src/experimental/include/tzdb/time_zone_private.h

## Purpose
Defines the private implementation object owned by `std::chrono::time_zone`.

## Important APIs/Data Structures
`time_zone::__impl` stores the zone name, a vector of `__tz::__continuation` records, and a reference to the rule database, with accessors for each.

## Control Flow
Construction captures the zone name and rules storage reference; parser code fills continuations, and query code reads them to compute time-zone transitions.

## Dependencies
Depends on chrono, string, vector, and `types_private.h`. Direct includes observed in the file include `chrono`, `string`, `vector`, `types_private.h`. Notable gates/macros include `_LIBCPP_BEGIN_NAMESPACE_STD`, `_LIBCPP_END_NAMESPACE_STD`, `_LIBCPP_HIDE_FROM_ABI`, `_LIBCPP_SRC_INCLUDE_TZDB_TIME_ZONE_PRIVATE_H`.

## Integration Points
Shared by `tzdb.cpp` when constructing zones and `time_zone.cpp` when resolving `sys_info`/`local_info`.

## Risks
The rules database is referenced, not owned, so lifetime must remain tied to the containing tzdb list; continuation mutation must finish before concurrent reads.

## Test/Build Signals
TZDB parsing and time-zone lookup tests indirectly validate this private type.
