# Research: sources/llvm-project/clang/test/Modules/extern_c.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/extern_c.cpp`
Purpose: checks importing C and C++ modules inside `extern "C"`, `extern "C++"`, namespaces, and C mode. Role: linkage-spec and namespace placement diagnostics regression. Risks/study notes: matrix is broad; key rule is namespace imports are invalid and C++ module imports under `extern "C"` warn unless explicitly suppressed.
