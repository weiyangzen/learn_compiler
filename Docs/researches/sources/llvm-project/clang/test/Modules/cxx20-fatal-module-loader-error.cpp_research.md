# Research: sources/llvm-project/clang/test/Modules/cxx20-fatal-module-loader-error.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/cxx20-fatal-module-loader-error.cpp`
Purpose: checks fatal handling of an invalid `.pcm` while AST dump still continues far enough to show local decl `n`. Role: robustness and diagnostic quality regression for module loader failures. Risk: loader should fail on zero-byte `A.pcm`.
