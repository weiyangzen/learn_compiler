# Research: sources/llvm-project/clang/test/Modules/explicit-build-missing-files.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/explicit-build-missing-files.cpp`
Purpose: checks that explicit PCMs lazily validate referenced files, tolerate missing embedded/modulemap files until needed, and produce targeted errors rather than cache-deletion advice. Role: robust loading/validation regression. Risks/study notes: many RUN cases manipulate file existence/mtime; good reference for which checks are eager versus demand-driven.
