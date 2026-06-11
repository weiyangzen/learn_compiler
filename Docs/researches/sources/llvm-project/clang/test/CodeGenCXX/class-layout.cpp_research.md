# Research: sources/llvm-project/clang/test/CodeGenCXX/class-layout.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/class-layout.cpp`
IR-type layout regression suite for empty classes, vptr placement, inheritance padding, bitfields, `#pragma pack`, and incomplete-type recursion crashes. Namespaces `Test1`..`Test8` encode specific layout cases; the integration point is AST record layout to LLVM type lowering, and the risk is ABI-visible padding/vtable mistakes or crashes during incomplete recursive translation.
