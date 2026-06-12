# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/StopPointSiteList.h

## Purpose
Declares a templated, address-keyed container for process stop-point sites such as breakpoint sites. It supports lookup by load address, lookup by site ID, range queries, and safe iteration.

## Important APIs/Data Structures
`StopPointSiteList<StopPointSite>` stores `std::map<lldb::addr_t, StopPointSiteSP> m_site_list` and a recursive mutex. APIs include `Add`, `FindByAddress`, `FindByID`, `FindIDByAddress`, breakpoint-containment query for breakpoint-site specialization, `ForEach`, remove by ID/address, `FindInRange`, `GetSize`, `IsEmpty`, `Sites`, `Clear`, and debug dumping.

## Control Flow
Process code adds sites keyed by load address. Stop handling performs address or ID lookup, while memory/range operations use `FindInRange` to discover sites overlapping a region. Removal erases by site ID or address when traps/resources are cleared.

## Dependencies
Depends on `BreakpointSite`, `Iterable`, `Stream`, mutexes, maps, shared pointers, and LLVM `find_if`.

## Integration Points
Specialized by process breakpoint/watchpoint-resource management. `Process` is a friend because it sometimes needs direct map access for fast site lookups.

## Risks
Duplicate address insertion is rejected with `UINT32_MAX`, so callers must handle already-existing sites. `FindInRange` must account for sites that begin before the lower bound but overlap the query.

## Test/Build Signals
Signals include process breakpoint site insertion/removal tests, memory reads over breakpoint opcodes, range-overlap tests, and duplicate-site scenarios.
