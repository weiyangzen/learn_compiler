# Research: sources/llvm-project/clang/test/Modules/prune-non-affecting-module-map-files-textual.c

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/prune-non-affecting-module-map-files-textual.c`
Purpose: tests that module maps only referenced for unrelated textual headers are treated as non-affecting and omitted from PCM inputs. Important artifacts are `X.modulemap`, `Y.modulemap`, `A.modulemap`, `B.modulemap`, and `-module-file-info` checks proving only affecting maps are recorded. Integration role is pruning unnecessary input dependencies to stabilize PCM identity.
