# Research: sources/llvm-project/clang/test/APINotes/Inputs/BrokenHeaders2/SomeBrokenLib.h

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/Inputs/BrokenHeaders2/SomeBrokenLib.h`
- Purpose: duplicate of the broken-header fixture for a separate APINotes error scenario.
- Important symbols: `do_something_with_pointers`.
- Dependencies/integration: used by the YAML conversion diagnostic test for duplicate function definitions.
- Risks/study notes: same API surface as the first fixture; distinction is directory-level test data.
