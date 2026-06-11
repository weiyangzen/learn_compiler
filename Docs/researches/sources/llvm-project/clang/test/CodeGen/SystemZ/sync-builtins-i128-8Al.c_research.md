# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/sync-builtins-i128-8Al.c

Source group: `group-005719-a6720cbf085b`
Grouped report: `Docs/researches/groups/group-005719-a6720cbf085b_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/sync-builtins-i128-8Al.c`
- Purpose: diagnostic test for underaligned 128-bit `__sync_*` operations.
- Important symbols: `Ptr` aligned to 8; functions `f1`-`f4` trigger different `__sync_*` families.
- Configuration: emit LLVM IR while checking stderr warnings with `2>&1 | FileCheck`.
- Dependencies: warning path in Clang semantic/codegen handling of `__sync` builtins.
- Integration role: enforces the policy that `__sync` on underaligned 16-byte objects warns and suggests `__atomic`.
- Risks: warning text is exact and user-facing.
- Study notes: unlike `__atomic`, these builtins have a stronger natural-alignment requirement in this test suite.
