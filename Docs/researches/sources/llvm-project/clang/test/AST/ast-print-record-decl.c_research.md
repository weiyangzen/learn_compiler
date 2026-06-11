# Research: sources/llvm-project/clang/test/AST/ast-print-record-decl.c

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-record-decl.c`
Large cross-language printer/LLVM regression for record declarations as `struct` or `union`, with optional C++ base lists via macros `KW` and `BASES`. It exercises attribute placement (`aligned`, `deprecated`, `may_alias`), self-references, decl groups, member pointers, out-of-line nested record definitions, and template default arguments; study note: comments call out known oddities in redecl linkage and implicit-attribute suppression, so this file is a dense map of record-printing edge cases.
