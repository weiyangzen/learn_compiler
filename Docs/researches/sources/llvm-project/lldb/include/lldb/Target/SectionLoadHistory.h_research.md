# Research: sources/llvm-project/lldb/include/lldb/Target/SectionLoadHistory.h

## Purpose
`SectionLoadHistory.h` tracks section load address mappings across process stop IDs. It preserves historical `SectionLoadList` snapshots so LLDB can resolve load addresses using the mapping valid at a specific point in process execution.

## Important APIs/Data Structures
`SectionLoadHistory` stores a map from stop ID to `SectionLoadListSP` plus a recursive mutex. `eStopIDNow` is a sentinel for the current stop ID.

APIs include `GetCurrentSectionLoadList`, `IsEmpty`, `Clear`, `GetLastStopID`, `GetSectionLoadAddress`, `ResolveLoadAddress`, `SetSectionLoadAddress`, two forms of `SetSectionUnloaded`, `Dump`, and protected `GetSectionLoadListForStopID`.

## Control Flow
When sections load or unload, callers update the list for a stop ID. Resolving an address at a stop ID retrieves the corresponding historical list, optionally resolving `eStopIDNow` to the newest list. Clearing and destruction lock and clear all snapshots.

## Dependencies
The header depends on LLDB public declarations, `SectionLoadList`, `SectionSP`, `Address`, `Stream`, `Target`, STL map, and recursive mutex.

## Integration Points
Targets and processes use section load history for symbolication, stack frames, breakpoints, and historical frames where the current module load map may differ from the map at the captured stop.

## Risks
Historical correctness depends on updating load/unload events with the correct stop ID. Reusing the wrong stop ID can make stack frame symbolication resolve to the wrong module. The map can grow with many load/unload events if not managed.

## Test/Build Signals
Tests should cover current and historical lookups, load/unload of one section, unload by old load address, unloading all instances, address resolution with and without section-end allowance, clearing, dumping, and concurrent access under locks.
