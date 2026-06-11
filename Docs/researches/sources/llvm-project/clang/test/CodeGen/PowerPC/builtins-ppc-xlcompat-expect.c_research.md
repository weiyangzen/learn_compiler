# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-expect.c

Source group: `group-005173-5b0fd9b8c53e`
Grouped report: `Docs/researches/groups/group-005173-5b0fd9b8c53e_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-expect.c`
- Purpose: checks `__builtin_expect` on `long` chooses width-correct `llvm.expect`.
- Important symbols: single function `testbuiltin_expect(long expression)`.
- Dependencies/config: `-O1 -disable-llvm-passes` to preserve the explicit `llvm.expect` call; 64-bit expects `i64`, 32-bit expects `i32`.
- Integration role: generic builtin test, but PPC target width determines the intrinsic signature and final return type shaping.
- Risks/study notes: useful for understanding how frontend canonicalizes branch prediction hints before later optimization passes erase them.
