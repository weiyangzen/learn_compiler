# Research: sources/llvm-project/clang/test/Analysis/cstring-should-not-invalidate.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/cstring-should-not-invalidate.cpp`
Regression suite proving modeled string APIs should not unnecessarily invalidate unrelated object state. Classes derived from `Base` allocate/delete `m_ptr` around calls to `strncpy`, `strlcpy`, `strncat`, and `strlcat`; afterward `rep.b` should remain known as `initB`. Risk/study note: one dedicated class checks that real out-of-bounds behavior is still reported, so the precision gain must not hide actual cstring bugs.
