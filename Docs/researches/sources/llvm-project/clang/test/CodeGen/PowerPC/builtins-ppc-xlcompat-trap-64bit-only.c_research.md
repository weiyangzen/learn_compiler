# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-trap-64bit-only.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-trap-64bit-only.c`
- Purpose: tests 64-bit-only trap builtins.
- Important symbols: `__tdw`, `__builtin_ppc_tdw`, `__builtin_ppc_trapd`, `__trapd`.
- Dependencies/config: 64-bit Linux/AIX positives, 32-bit AIX negative diagnostics.
- Integration role: confirms correct mapping to `llvm.ppc.tdw` and `llvm.ppc.trapd` and enforces width gating.
- Risks/study notes: `trapd` takes a `double` source but the checked intrinsic consumes an integer form after conversion in surrounding IR.
