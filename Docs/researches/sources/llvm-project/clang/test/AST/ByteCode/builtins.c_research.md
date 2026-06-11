# Research: sources/llvm-project/clang/test/AST/ByteCode/builtins.c

Source group: `group-005011-5e3a9dc05bfb`
Grouped report: `Docs/researches/groups/group-005011-5e3a9dc05bfb_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/builtins.c`
- Purpose: C-mode smoke/regression tests for builtin folding and rejection paths in the bytecode interpreter.
- Important symbols/configuration: struct-backed string buffer for `strlen`, illegal `__atomic_is_lock_free`, null-pointer arithmetic into `__builtin_strlen`, `strcmp` on incompatible storage, and invalid `__builtin_bswap64("")`.
- Dependencies/integration: `%clang_cc1` with/without new interpreter in C mode using `-verify=expected,both` and `ref,both`.
- Risks/study notes: intentionally mixes compile-time constant requirements with C builtins that resemble libc. Good for catching invalid constant folding of pointers and string builtins in C, not C++.
