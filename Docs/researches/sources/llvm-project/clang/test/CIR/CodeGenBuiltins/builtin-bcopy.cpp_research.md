# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-bcopy.cpp

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-bcopy.cpp`
- Purpose: tests `__builtin_bcopy` and `bcopy` call folding to memmove-style IR, including conditional expressions/branches and address-of-pointer cases.
- Important symbols: `foo` checks array decay, bitcasts to `void*`, byte-count computation, and `cir.libc.memmove`; `test_conditional_bcopy` and `another_conditional_bcopy` ensure control flow emits branch-local memmoves without PHIs; `testbcopy` shows library call folding; `testaddressof` combines `__builtin_addressof` with bcopy.
- Dependencies/integration/risk/study notes: depends on CIR libc-memory ops mapping to `llvm.memmove`; the main risk is argument order/size calculation mistakes or CFG formation that introduces unnecessary PHIs and changes semantics.
