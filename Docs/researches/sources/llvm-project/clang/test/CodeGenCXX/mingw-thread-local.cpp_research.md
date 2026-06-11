# Research: sources/llvm-project/clang/test/CodeGenCXX/mingw-thread-local.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mingw-thread-local.cpp`
Purpose: confirms MinGW emits an extern-weak TLS init thunk declaration for an external `thread_local` variable. Key symbol is `var` and the expected `_ZTH3var` declaration used by `get()`. Dependencies/integration: GNU Windows TLS model. Risks/study notes: minimal linkage test; breakage here usually means wrong TLS access protocol rather than wrong expression semantics.
