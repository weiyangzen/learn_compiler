# Research: sources/llvm-project/clang/test/Modules/build-session-validation-relocated-modules.c

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/build-session-validation-relocated-modules.c`
Purpose: tests relocation checks under `-fmodules-validate-once-per-build-session` when frameworks move between search paths. Key config: session timestamp, preferred/fallback framework dirs, `-Rmodule-validation`. Role: module cache validation and relocation detection regression. Risks/study notes: timestamp ordering is essential; relocation should only be checked in the “newer session” case.
