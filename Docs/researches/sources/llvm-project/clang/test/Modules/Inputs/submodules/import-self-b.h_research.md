# Research: sources/llvm-project/clang/test/Modules/Inputs/submodules/import-self-b.h

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/submodules/import-self-b.h`
Purpose: exercises `@import` of a sibling submodule during its own build and mixed visibility. Dependencies: `@import import_self.c`, `import-self-d.h`, visible `MyTypeA`, `MyTypeD`. Role: regression for self-import timing and visibility bugs. Risks/study notes: inline comments mark expected broken/odd behavior under test.
