# Research: sources/llvm-project/clang/test/Sema/invalid-decl.c

Source group: `group-006054-2cb2a6a25d76`
Grouped report: `Docs/researches/groups/group-006054-2cb2a6a25d76_research.md`

## `sources/llvm-project/clang/test/Sema/invalid-decl.c`
Purpose: collects malformed declaration cases including missing identifiers, invalid typedefs returning function types, fields declared as functions, bad parameter lists, ellipsis misuse, and unknown types. Important symbols/config: `xtype`, `ytype`, `FunctionType`, `hid_t`, `test2/test3`, and `ellipsis1(...)`; integration role is general declaration error recovery coverage; risk/study note: several cases intentionally trigger cascades to ensure later references like `(void)bar;` still parse.
