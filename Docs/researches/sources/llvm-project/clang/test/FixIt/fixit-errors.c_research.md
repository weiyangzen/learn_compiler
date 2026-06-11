# Research: sources/llvm-project/clang/test/FixIt/fixit-errors.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-errors.c`
Purpose: broad C fix-it regression set for tag mismatch, function-call/member syntax, and misplaced `_Noreturn`. Symbols/config: `struct s` vs `union s`, `get_origin->x`, C11-gated `_Noreturn` tests. Deps/integration: parser, Sema, language-mode gating. Risks/study: mixes recoverable and unrecoverable diagnostics; fix-it applicability depends on standard version.
