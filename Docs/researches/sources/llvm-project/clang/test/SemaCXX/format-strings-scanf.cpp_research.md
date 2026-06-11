# Research: sources/llvm-project/clang/test/SemaCXX/format-strings-scanf.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/format-strings-scanf.cpp`
Purpose: verifies `format(scanf)` checking on a variadic template wrapper and a wide set of argument pointee types. Symbols/config: template `scan`, union `bag` holding integer and floating variants, and many `scan("%...")` calls with expected mismatch diagnostics. Dependencies/integration: covers attribute handling on templates plus scanf-specific type rules for length modifiers and floating formats. Risks/study: the wrapper intentionally triggers GCC-compat warning because the annotated function template is not itself variadic in the C sense.
