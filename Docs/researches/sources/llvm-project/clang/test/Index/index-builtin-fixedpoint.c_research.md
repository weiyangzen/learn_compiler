# Research: sources/llvm-project/clang/test/Index/index-builtin-fixedpoint.c

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-builtin-fixedpoint.c`
USR regression for the builtin fixed-point type `_Accum`. The only declaration is overloadable `testFixedPoint(_Accum)`, indexed under `-ffixed-point`, with the check asserting builtin-type encoding in the USR. Integration is ABI-ish naming stability for builtin types.
