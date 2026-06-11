# Research: sources/llvm-project/clang/test/Sema/warn-fortify-source.c

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-fortify-source.c`
- Purpose: semantic test for Clang’s fortified builtins/object-size diagnostics around fixed-size buffers, format expansion, and compile-time reachability. It runs in C and C++, with and without `USE_BUILTINS`, and with the experimental constant interpreter.
- Important symbols/config: hand-declared `sprintf`, `memcpy`, `bcopy`, `bzero`; macro-switch between plain `memcpy` and `__builtin_memcpy`; many `expected-warning` annotations exercise `memcpy`, `str*`, `memmove`, `memset`, `snprintf`/`vsnprintf`, `__builtin___sprintf_chk`, and plain `sprintf`.
- Dependencies/integration: relies on Clang test harness `%clang_cc1 -verify` and builtin knowledge of buffer sizes, format widths, NUL-in-format detection, and constant-folded dead code.
- Risks/study notes: tests exact diagnostic wording, so implementation churn can break it; it deliberately includes no-warning cases for unreachable branches and exact-fit copies; C++ template instantiation coverage at the end checks that warnings survive dependent contexts and produce instantiation notes.
