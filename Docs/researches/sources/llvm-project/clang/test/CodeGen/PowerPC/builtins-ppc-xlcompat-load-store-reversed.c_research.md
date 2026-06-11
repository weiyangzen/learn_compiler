# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-load-store-reversed.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-load-store-reversed.c`
- Purpose: covers 16-bit and 32-bit reversed-endian scalar load/store builtins on 32-bit and 64-bit PPC.
- Important symbols: `test_builtin_ppc_store2r`, `store4r`, `load2r`, `load4r`.
- Dependencies/config: separate `CHECK` and `CHECK-32B`; notable difference is pointer alignment in globals on 32-bit vs 64-bit.
- Integration role: locks down zero-extension/truncation around 16-bit operations and direct intrinsic use for 32-bit operations.
- Risks/study notes: for `store2r`/`load2r` the frontend explicitly widens/narrows around the intrinsic’s `i32` interface.
