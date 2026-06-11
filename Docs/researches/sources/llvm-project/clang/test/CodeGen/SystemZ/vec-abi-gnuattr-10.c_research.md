# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-10.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-10.c`
- Purpose: negative control showing varargs calls without actual vector arguments should not emit the module flag.
- Important symbols/config: vector typedef exists but only scalar `int Var` is passed to `bar(int, ...)`.
- Dependencies/integration: distinguishes “vector type present in TU” from “vector ABI actually exposed”.
- Risks/study notes: important suppression case against purely syntactic scans.
