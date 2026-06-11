# Research: sources/llvm-project/clang/test/CodeGen/mangle-ms.c

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/mangle-ms.c`
Purpose: tests coexistence of ordinary C names and `__attribute__((overloadable))` names under the Windows/MS ABI. Functions `f` and `g` each appear once as a normal C symbol and once as an overloadable function taking a different function-pointer type, and the checks ensure only overloadable versions get MS-style decorated names. Integration role: this guards Clang’s overloadable-in-C extension against symbol collisions. Study note: the key detail is that the same source identifier can legally map to two distinct linkage names.
