# Research: sources/llvm-project/clang/include/clang/Basic/ObjCRuntime.h

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/ObjCRuntime.h`
- Value object describing which Objective-C runtime family/version Clang is targeting and what behaviors that implies.
- Important symbols:
  - `ObjCRuntime::Kind`: `MacOSX`, `FragileMacOSX`, `iOS`, `WatchOS`, `GCC`, `GNUstep`, `ObjFW`.
  - Query methods for runtime capabilities: ARC support, native ARC/weak, retain/release entrypoints, alloc entrypoints, optimized setters, constant literals, subscripting, pointer arithmetic, terminate support, class stubs, direct dispatch, unwind exceptions, etc.
  - Parsing/stringification: `tryParse`, `getAsString`, stream insertion operator.
- Dependencies/configuration:
  - Uses `VersionTuple`, `Triple::ArchType`, hashing support, and `StringRef`.
- Integration role:
  - Converts a target runtime string/version into many semantic and CodeGen feature switches used throughout Objective-C handling.
- Risks:
  - Behavior is heavily table-driven by hard-coded version thresholds; subtle platform changes require careful updates.
  - Several methods note approximations or library/runtime mismatches, especially for GNU-family runtimes.
- Study notes:
  - This header is a policy table; read method-by-method rather than as one abstraction.
