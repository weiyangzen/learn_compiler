# Research: sources/llvm-project/clang/test/Sema/warn-lifetime-safety-misplaced-lifetimebound-intra-tu.cpp

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-misplaced-lifetimebound-intra-tu.cpp`
- Purpose: intra-TU analogue of the previous file, warning when `[[clang::lifetimebound]]` first appears only on a later definition and is invisible to earlier callers/redecls.
- Important symbols/config: covers free functions, methods, template specializations, anonymous-namespace/internal-linkage functions, static functions, friends, and specialization declarations.
- Dependencies/integration: verifies source-order visibility rules within one translation unit.
- Risks/study notes: comments note current diagnostic imperfections for inherited attributes and specialization handling; still valuable as a regression suite for annotation placement diagnostics.
