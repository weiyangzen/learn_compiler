# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/inline-asm-constraints-error.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/inline-asm-constraints-error.c`
This is a negative test for PPC inline-asm constraint validation on AIX/XCOFF targets. `foo` uses `asm goto` with input constraint `"a"` on a label address, and the test requires Clang to reject it as unsupported. Its role is guarding the target constraint table; the risk is reintroducing legacy acceptance of `"a"`.
