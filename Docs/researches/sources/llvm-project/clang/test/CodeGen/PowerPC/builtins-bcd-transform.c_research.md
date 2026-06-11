# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-bcd-transform.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-bcd-transform.c`
Purpose: positive coverage for BCD transform builtins with legal immediates `0/1`; key symbols are `__builtin_ppc_national2packed`, `packed2national`, `packed2zoned`, and `zoned2packed`, each checked against corresponding `llvm.ppc.*` intrinsics; integration role is locking header/builtin lowering for text/packed-decimal transforms; risk/study note: the file explicitly documents its limited scope to valid immediate cases.
