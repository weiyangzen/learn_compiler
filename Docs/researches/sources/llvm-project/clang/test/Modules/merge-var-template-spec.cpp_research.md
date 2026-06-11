# Research: sources/llvm-project/clang/test/Modules/merge-var-template-spec.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-var-template-spec.cpp`
Purpose/role: tests merging/redefinition rules for variable templates plus explicit and partial specializations inside one modular library. Important symbols/configuration: `zero<T>`, explicit `zero<Int>`, partial `zero<T*>`, later client repeats those definitions and expects redefinition errors while allowing new `zero<int**>` specializations. Dependencies/integration: module `library` with submodules `var1` and `var2`. Risks/study notes: useful reference for which specialization forms are considered duplicate versus new.
