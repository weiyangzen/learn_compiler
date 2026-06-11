# Research: sources/llvm-project/clang/test/AST/ast-dump-APValue-addrlabeldiff.c

Source group: `group-005014-167549e6fa97`
Grouped report: `Docs/researches/groups/group-005014-167549e6fa97_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-APValue-addrlabeldiff.c`
Purpose: checks APValue dumping for GNU label-address subtraction in C23 and across PCH serialization. The key constant is `constexpr __INTPTR_TYPE__ ar = &&l2 - &&l1;`, and the expected printed value is `AddrLabelDiff`; dependency is support for label addresses and constant evaluation in the C frontend. Risk: exotic constant kind, target/ABI dependence, and serializer coverage for nonstandard APValue forms.
