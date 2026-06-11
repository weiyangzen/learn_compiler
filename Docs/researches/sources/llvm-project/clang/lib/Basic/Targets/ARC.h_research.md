# Research: sources/llvm-project/clang/lib/Basic/Targets/ARC.h

Source group: `group-004853-d5e3e73f9668`
Grouped report: `Docs/researches/groups/group-004853-d5e3e73f9668_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/ARC.h`
- Purpose: Declares a compact `ARCTargetInfo` with fixed ABI/layout assumptions for the ARC backend.
- Important symbols/config: constructor sets alignment model, pointer/integer typedefs, zero-length bitfield alignment, disables asm variants, and resets data layout; builtins are empty; register list is fixed inline; `BuiltinVaListKind` is `VoidPtrBuiltinVaList`.
- Dependencies/integration: only depends on base `TargetInfo`/`TargetOptions` and triple; almost no parser-driven feature logic.
- Risks: `validateAsmConstraint()` is hardcoded to `false`, so any future inline-asm support requires deliberate front-end work; register naming lives in-header, so ABI changes must touch source, not generated tables.
- Study notes: good file to inspect for the minimum contract a Clang target must satisfy.
