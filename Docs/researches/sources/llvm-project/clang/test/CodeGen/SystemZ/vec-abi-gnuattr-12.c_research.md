# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-12.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-12.c`
- Purpose: positive test for vector varargs passed via a local function pointer parameter.
- Important symbols/config: `foo(void (*bar)(int, ...))` passes `v4i32 Var` to `(*bar)(0, Var)`.
- Dependencies/integration: ABI exposure analysis must inspect function pointer parameter types and call operands within exported functions.
- Risks/study notes: unlike global-pointer tests, this one proves local values can still expose ABI when the surrounding function is externally visible.
