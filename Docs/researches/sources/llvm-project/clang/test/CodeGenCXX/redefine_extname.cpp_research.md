# Research: sources/llvm-project/clang/test/CodeGenCXX/redefine_extname.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/redefine_extname.cpp`
Validates `#pragma redefine_extname` on Solaris-style C symbols, including a deferred rename case and the rule that the pragma must not affect C++ functions. Key points are `statvfs64`→`statvfs`, `foo`→`bar`, a same-named local variable, and the explicit negative check for `foo_cpp`; risk is name-resolution confusion when structs, locals, and pragmas share identifiers.
