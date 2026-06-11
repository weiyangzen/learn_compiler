# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-load-store-reversed-64bit-only.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-load-store-reversed-64bit-only.c`
- Purpose: tests 64-bit-only reversed-endian scalar load/store builtins.
- Important symbols: `test_builtin_ppc_store8r` and `test_builtin_ppc_load8r`.
- Dependencies/config: 64-bit Linux/AIX positive runs; 32-bit AIX negative diagnostics.
- Integration role: validates frontend gating and mapping to `llvm.ppc.store8r` / `llvm.ppc.load8r`.
- Risks/study notes: these are scalar byte-reversal helpers, distinct from the vector reversed-load/store tests elsewhere.
