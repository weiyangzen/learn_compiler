# Research: sources/llvm-project/lldb/source/Target/SectionLoadHistory.cpp

## Purpose
`SectionLoadHistory.cpp` maintains a stop-id-indexed history of `SectionLoadList` snapshots. It lets LLDB answer load-address queries for the current process state or for prior stop ids while preserving copy-on-write section load mappings.

## Important APIs and Data Structures
- `m_stop_id_to_section_load_list` maps stop ids to `SectionLoadListSP`.
- `m_mutex` is a recursive mutex protecting the history.
- `GetSectionLoadListForStopID(stop_id, read_only)` returns an existing snapshot, nearest prior read-only snapshot, or creates a new copy for mutation.
- `GetCurrentSectionLoadList`, `GetSectionLoadAddress`, and `ResolveLoadAddress` expose read paths.
- `SetSectionLoadAddress` and `SetSectionUnloaded` mutate the snapshot for a specific stop id.
- `GetLastStopID`, `IsEmpty`, `Clear`, and `Dump` provide management/diagnostics.

## Control Flow
Read-only lookup for `eStopIDNow` returns the latest snapshot. Read-only lookup for a concrete stop id returns the exact snapshot or nearest earlier snapshot. Mutating lookup asserts the caller is not using `eStopIDNow`; if the stop id already exists it returns that list, otherwise it copies the most recent list into a new entry for the requested stop id. Empty history creation normalizes `eStopIDNow` to stop id zero. Public operations lock the mutex, obtain the appropriate list, and delegate load/unload/resolve behavior to `SectionLoadList`.

## Dependencies
- `SectionLoadList` stores the actual section-to-address and address-to-section maps.
- `SectionSP`, `Address`, `Target`, and `Stream` provide section identity, resolved addresses, dump context, and output.
- LLDB stop-id conventions include `eStopIDNow`.

## Integration Points
- `Target` and dynamic loader code use this history to track image/section loads across process stops.
- Stack/symbolication and memory resolution paths can resolve addresses against historical load maps.
- Diagnostic commands can dump stop-id-specific section mappings.

## Risks
- Copy-on-write uses the latest valid list as the basis for new mutation snapshots; callers must pass monotonically meaningful stop ids.
- Returning nearest prior snapshots for read-only queries can hide missing exact stop ids unless callers understand the semantics.
- Recursive locking simplifies delegation but may mask lock-order problems with `SectionLoadList`.
- The first empty-history call with `eStopIDNow` creates stop id zero, which becomes the baseline snapshot.

## Test/Build Signals
- Tests should cover empty history initialization, current lookup, exact and nearest-prior stop-id lookup, copy-on-write mutation, and unload behavior across stops.
- Address-resolution tests should verify historical mappings remain unchanged after later mutations.
- Dump tests can validate stop ids and delegated section-list output.
