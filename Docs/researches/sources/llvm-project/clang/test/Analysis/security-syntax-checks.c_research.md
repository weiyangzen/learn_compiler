# Research: sources/llvm-project/clang/test/Analysis/security-syntax-checks.c

Source group: `group-005046-e97b1e3cfdb4`
Grouped report: `Docs/researches/groups/group-005046-e97b1e3cfdb4_research.md`

## `sources/llvm-project/clang/test/Analysis/security-syntax-checks.c`
Purpose: regression for `security.insecureAPI` on builtin libc entry points, especially that builtin spellings don’t crash and still map to the insecure API diagnostics. Important symbols are `__builtin_strncpy`, `__builtin_memset`, `__builtin_memcpy`, `__builtin_sprintf`, `__builtin_fprintf`, gated by `__STDC_VERSION__ > 199901`. Integration role is builtin-to-checker name normalization; risk is C standard version gating drifting from diagnostic policy.
