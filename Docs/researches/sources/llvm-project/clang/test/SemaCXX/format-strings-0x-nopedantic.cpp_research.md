# Research: sources/llvm-project/clang/test/SemaCXX/format-strings-0x-nopedantic.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/format-strings-0x-nopedantic.cpp`
Purpose: checks that in non-pedantic C++11 mode `%p` with `char *` in `printf` produces no diagnostics. Symbols/config: local `extern "C"` declarations for `scanf`/`printf` and a single `f(char *c)` call. Dependencies/integration: complements stricter format-string tests by pinning the permissive baseline. Risks/study: mainly a warning-policy check, not deep format analysis.
