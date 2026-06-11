# Research: sources/llvm-project/clang/lib/Basic/XRayInstr.cpp

Source group: `group-004855-ade32cdd4105`
Grouped report: `Docs/researches/groups/group-004855-ade32cdd4105_research.md`

## `sources/llvm-project/clang/lib/Basic/XRayInstr.cpp`
- Purpose: Parses and serializes XRay instrumentation attribute/value sets.
- Important symbols/configuration: `parseXRayInstrValue()` maps strings like `all`, `custom`, `function-entry`, `typed`, `none` to bitmask enums; `serializeXRayInstrValue()` emits canonical string forms from an `XRayInstrSet`.
- Dependencies/integration: Small utility layer atop `XRayInstrKind`/`XRayInstrMask`; likely used by attribute parsing and AST serialization.
- Risks/study notes: Serialization collapses entry+exit to `function`; unknown strings parse to `None`, so callers must distinguish explicit `none` from invalid input elsewhere if needed.
