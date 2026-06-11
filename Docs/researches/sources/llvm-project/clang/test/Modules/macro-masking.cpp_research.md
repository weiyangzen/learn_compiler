# Research: sources/llvm-project/clang/test/Modules/macro-masking.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/macro-masking.cpp`
Purpose/role: checks whether an `#undef` from imported module state masks a macro definition, with and without local submodule visibility. Important symbols/configuration: includes `a.h`, then under `LOCAL_VISIBILITY` expects `MACRO` still defined, otherwise expects it undefined. Dependencies/integration: `%S/Inputs/macro-masking`. Risks/study notes: captures an important LSV semantic change: hidden `undef` should not override an unrelated visible `define`.
