# Research: sources/llvm-project/lldb/include/lldb/Target/PathMappingList.h

## Purpose
`PathMappingList.h` declares a thread-safe source path remapping table. It maps original paths to replacement paths for debug info, source lookup, reverse lookup, and JSON/dump presentation.

## Important APIs/Data Structures
`PathMappingList` stores a vector of `(ConstString, ConstString)` pairs, a modification id, and optional change callback/baton guarded by mutexes. APIs include `Append`, `AppendUnique`, `Clear`, `Dump`, `ToJSON`, `GetSize`, `GetPathsAtIndex`, `Insert`, `Remove`, `Replace`, `RemapPath` overloads, `ReverseRemapPath`, `FindFile`, and `GetModificationID`.

## Control Flow
Mutating operations update `m_pairs`, increment modification state in implementation, and optionally notify the callback. Remapping searches for matching path prefixes and returns either a `ConstString`/`FileSpec` remap. `FindFile` performs filesystem existence checks, while `RemapPath(..., only_if_exists=false)` can avoid expensive stats.

## Dependencies
The header depends on `ConstString`, `Status`, LLVM `Error`/`JSON`, standard containers/mutex/optional/vector, and `FileSpec`/`Stream` declarations.

## Integration Points
This list is used by target source-map settings, debug-info source resolution, breakpoint/source display, and reverse mapping paths back to original debug-info locations.

## Risks
Filesystem checks can be expensive, especially for network remaps, so hot debug-info parsing should use non-statting paths. Prefix matching must avoid accidental partial component matches. Callback invocation must avoid deadlocks with the pair mutex and callback mutex.

## Test/Build Signals
Tests should cover append/unique semantics, insert/remove/replace by index and path, JSON output, modification ids, non-statting remap, existence-checked find, reverse remap, and callback notification flags.
