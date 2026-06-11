# Research: sources/llvm-project/llvm/lib/IR/TypeFinder.cpp

Source group: `group-006353-94cf3a968202`
Grouped report: `Docs/researches/groups/group-006353-94cf3a968202_research.md`

## `sources/llvm-project/llvm/lib/IR/TypeFinder.cpp`
Purpose: discovers struct types reachable from a module’s IR, constants, metadata, and attributes.

Important symbols/configuration:
- `TypeFinder::run(const Module&, bool onlyNamed)`: top-level traversal.
- `OnlyNamed`, `VisitedConstants`, `VisitedTypes`, `VisitedMetadata`, `VisitedAttributes`, `StructTypes`: deduplication and output state.
- `incorporateType`, `incorporateValue`, `incorporateMDNode`, `incorporateAttributes`: recursive walkers.

Dependencies:
- Full-module traversal over globals, aliases, ifuncs, functions, instructions, metadata, debug records, and attributes.
- Special handling for `GetElementPtrInst` source element types, `AllocaInst` allocated types, `CallBase` attributes, `MetadataAsValue`, `ValueAsMetadata`, `DIArgList`, `DbgVariableRecord`.

Integration role:
- Collects type information that is not obvious from direct type references alone, especially when types are hidden in constants, metadata, or attributes.
- Likely used by bitcode writing/linking/analysis paths that need a closed set of referenced struct types.

Risks:
- Output ordering is visitation-driven, not obviously canonical.
- Only struct types are accumulated in `StructTypes`, even though traversal touches all types.
- Correctness depends on covering all “hidden type” locations; debug/metadata evolution can create maintenance burden.

Study notes:
- This file is mostly about coverage completeness, not complex algorithms.
- The metadata and debug-record paths are the main places where older mental models may miss hidden type reachability.
