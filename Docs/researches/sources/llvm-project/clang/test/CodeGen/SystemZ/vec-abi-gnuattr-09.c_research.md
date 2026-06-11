# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-09.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-09.c`
- Purpose: positive test that passing a vector argument to a varargs function exposes the vector ABI.
- Important symbols/config: `bar(int N, ...);`, `foo()` passes `Var` as variadic argument.
- Dependencies/integration: requires analysis of actual call operands, not just declared fixed parameters.
- Risks/study notes: varargs are a key ABI surface because classification affects `va_list` conventions; suppressing the flag here would be incorrect.
