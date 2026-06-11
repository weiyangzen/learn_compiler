# Research: sources/llvm-project/clang/test/CIR/CodeGen/dynamic-cast.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/dynamic-cast.cpp`
General dynamic-cast lowering around the `cir-cxxabi-lowering` pass. Before lowering it uses `cir.dyn_cast` plus `#cir.dyn_cast_info`; after lowering it either calls `__dynamic_cast`, computes complete-object pointers from vtable metadata, or calls `__cxa_bad_cast`, and it explicitly guards against emitting const-qualified RTTI symbols.
