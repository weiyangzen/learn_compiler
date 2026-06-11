# Research: sources/llvm-project/clang/test/Modules/merge-concepts-cxx-modules.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/merge-concepts-cxx-modules.cpp`
Purpose/role: tests concept merging and ambiguity across named C++20 modules. Important symbols/configuration: modules `same_as`, `concepts`, `format`, `conflicting`; `format` and local TU both use `same_as`, while `ConflictingConcept` exists with incompatible templates in two imported modules; expected ambiguity at `ConflictingConcept auto x = 10`. Dependencies/integration: both full and reduced BMI builds are exercised. Risks/study notes: shows that concept names obey ordinary ambiguity rules after module import.
