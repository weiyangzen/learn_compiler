# Research: sources/llvm-project/clang/test/CodeGen/builtins-bitint.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-bitint.c`
C23 `_BitInt` regression for generic bit builtins `__builtin_popcountg`, `ctzg`, and `clzg` at `-O0` and `-O1`. The central invariant is zero-extension of narrow intrinsic results (`i1`, `i2`) back to `i32`, preventing negative/sign-extended answers for sub-byte widths.
