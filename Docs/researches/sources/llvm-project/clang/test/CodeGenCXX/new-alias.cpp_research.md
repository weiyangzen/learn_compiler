# Research: sources/llvm-project/clang/test/CodeGenCXX/new-alias.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/new-alias.cpp`
Purpose: checks that an aliased global `operator new` still gets emitted as `_Znwm` aliasing `something`, and that ordinary `new int` calls through it. Key symbols are `something`, `operator new(size_t) __attribute__((alias("something")))`, and `pr16715`. Dependencies/integration: alias emission and builtin-new call formation on x86_64 Linux. Risks/study notes: regression target is frontend/backend interaction around builtin allocation symbols with aliases.
