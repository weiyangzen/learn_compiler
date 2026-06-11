# Research: sources/llvm-project/llvm/lib/CodeGen/StaticDataAnnotator.cpp

Source group: `group-006313-f3f11e27deee`
Grouped report: `Docs/researches/groups/group-006313-f3f11e27deee_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/StaticDataAnnotator.cpp`
Purpose: module pass that applies profile-derived section prefixes to eligible globals using `StaticDataProfileInfo`.

Important symbols/configuration:
- Requires `StaticDataProfileInfoWrapperPass` and `ProfileSummaryInfoWrapperPass`.
- `runOnModule()` exits early if no profile summary exists.
- For each global, it checks `llvm::memprof::IsAnnotationOK(GV)` and then calls `GV.setSectionPrefix(SDPI->getConstantSectionPrefix(&GV, PSI))`.

Dependencies:
- Profile summary analysis and the shared static-data profile info wrapper.
- Legacy module pass infrastructure.

Integration role:
- Final annotation stage in a three-pass design: machine pass collects usage hotness, wrapper stores it, module pass writes section prefixes on IR globals.

Risks:
- Only updates globals allowed by `memprof::IsAnnotationOK`; others are silently ignored.
- Depends entirely on prior population of `StaticDataProfileInfo`; this file does not compute hotness itself.

Study notes:
- The large comment explains why this is split across machine/module passes in legacy PM.
- Minimal code, mostly orchestration.
