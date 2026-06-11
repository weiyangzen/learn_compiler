# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-06.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-06.c`
- Purpose: positive test that passing a local function with vector signature to a global function exposes the vector ABI.
- Important symbols/config: `GlobFun(v4i32 (*f)(v4i32));`, local static `foo(v4i32)` returning its argument, exported `fun()` passes `foo`.
- Dependencies/integration: exposure detector must inspect function pointer arguments and address-taken local functions.
- Risks/study notes: this covers ABI escape by export of callable type rather than immediate call site use.
