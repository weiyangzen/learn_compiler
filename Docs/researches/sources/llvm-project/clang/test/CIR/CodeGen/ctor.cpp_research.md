# Research: sources/llvm-project/clang/test/CIR/CodeGen/ctor.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/ctor.cpp`
Broad constructor-lowering matrix for CIR: C1/C2 emission, variadic constructors, delegating constructors, member/base initialization, union-field initialization, and multiple inheritance base offsets. The visible gap is constructor alias support (`-mconstructor-aliases`) being NYI here; study the `cir.base_class_addr`, `cir.get_member`, and delegating-call patterns because they are the ABI-relevant anchors.
