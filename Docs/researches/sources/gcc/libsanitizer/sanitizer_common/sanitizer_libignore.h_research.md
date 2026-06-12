# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_libignore.h

## Purpose
This header declares the `LibIgnore` suppression structure used to decide whether a program counter falls inside an ignored or instrumented dynamic library.

## Important APIs/Data Structures
- `class LibIgnore`
- Public API: constructor, `AddIgnoredLibrary`, `IgnoreNoninstrumentedModules`, `OnLibraryLoaded`, `OnLibraryUnloaded`, `IsIgnored`, `IsPcInstrumented`
- Internal structs:
  - `Lib` for suppression templates and matched library names
  - `LibCodeRange` for executable address ranges with atomic end publication
- Fixed capacities for ignored ranges, instrumented ranges, and tracked libraries

## Control Flow
- Hot-path `IsIgnored` scans the published ignored ranges first, then optionally suppresses any PC not found in instrumented ranges
- `IsPcInstrumented` linearly scans the published instrumented ranges
- Mutation operations are declared here and implemented in the `.cpp` file under a mutex

## Dependencies
- `sanitizer_internal_defs.h`, `sanitizer_common.h`, `sanitizer_atomic.h`, `sanitizer_mutex.h`

## Integration Points
This class is intended for use by interceptor/reporting code that wants a fast PC-level suppression check after library load events have published the relevant executable ranges.

## Risks
- Hot-path lookups are linear scans over fixed arrays; acceptable only if range counts stay moderate.
- The class is deliberately non-copyable, reflecting mutable shared state with lock and atomic coordination.

## Test/Build Signals
- The split between hot atomic range arrays and cold mutex-protected library metadata is an architectural signal that lookup speed matters.
- Fixed maxima such as `kMaxIgnoredRanges` and `kMaxInstrumentedRanges` are explicit capacity constraints that tests should cover under stress.
