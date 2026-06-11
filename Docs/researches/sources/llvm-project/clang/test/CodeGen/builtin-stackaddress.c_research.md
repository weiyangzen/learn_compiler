# Research: sources/llvm-project/clang/test/CodeGen/builtin-stackaddress.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-stackaddress.c`
Tiny CodeGen test for `__builtin_stack_address`. It exists to ensure the builtin becomes `llvm.stackaddress.p0()` directly, making it a pure lowering smoke test.
