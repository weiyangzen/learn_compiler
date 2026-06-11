# Research: sources/llvm-project/clang/test/Sema/struct-packed-align.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/struct-packed-align.c`
- Purpose: validates record/union size and alignment computation for `packed`, `aligned`, flexible arrays, bit-fields, and platform-specific ABI exceptions.
- Important symbols/configuration: `extern int x[cond ? 1 : -1]` assertions encode expected `sizeof` / `__alignof`; `packed_chars` captures old GCC/Clang packed-char-bitfield compatibility behavior; `_WIN32`, `__SCE__`, `_AIX`, `__s390x__`, ARM-state branches document target splits.
- Dependencies/integration: multiple target triples, including Windows and PS4/PS5; this is layout/ABI coverage rather than just diagnostics.
- Risks/study notes: fragile to ABI changes; if target layout rules or compatibility shims move, many assertions shift at once.
