# Research: sources/llvm-project/clang/test/Modules/merge-template-specializations.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-template-specializations.cpp`
Purpose/role: regression test for merging explicit/partial template specializations from multiple modular headers. Important symbols/configuration: includes `c.h`, defines `X x;`, and `use_var_template<int>(0);` under C++11 with local submodule visibility. Dependencies/integration: `%S/Inputs/merge-template-specializations`. Risks/study notes: variable templates plus class specializations both participate here.
