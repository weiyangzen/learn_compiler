# Research: sources/llvm-project/clang/test/Sema/string-concat.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/string-concat.c`
- Purpose: regression test for `-Wstring-concatenation`, mainly to catch missing commas between adjacent string literals in array initializers.
- Important symbols/configuration: `missing_comma*` cases cover plain, `wchar_t`, and C++11 `u8` literals; `macro_test*` and `SUPPRESS` cover macro suppression; `extra_parens_to_suppress_warning` documents the explicit escape hatch.
- Dependencies/integration: runs in both C and C++ via `%clang_cc1 ... -verify`; exercises Sema’s warning heuristic over aggregate initialization, literal adjacency, macro expansion, and deliberate concatenation.
- Risks/study notes: diagnostics are intentionally heuristic and formatting-sensitive; this file records current non-warning cases for macros, full-initializer concatenation, struct members, and parenthesized literals.
