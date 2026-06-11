# Research: sources/llvm-project/clang/test/CodeGen/ifunc-win.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/ifunc-win.c`
Purpose: tests Windows lowering of GNU-style `ifunc` into resolver-backed global function pointers plus a constructor for initialization. Important symbols are `foo`, `foo_ifunc`, `f1`, `f2`, `bar`, `goo`, `goo_ifunc`, `bar2`, `hoo`, `hoo_ifunc`, and `global`; checks validate indirect-call lowering and sanitizer-related resolver attrs. Dependencies are AArch64 Windows target, constructor registration via `llvm.global_ctors`, and ifunc emulation strategy. Integration role is ABI/runtime correctness on a platform without native ELF ifunc; risks are missing initialization or instrumenting resolvers when sanitizers should suppress that.
