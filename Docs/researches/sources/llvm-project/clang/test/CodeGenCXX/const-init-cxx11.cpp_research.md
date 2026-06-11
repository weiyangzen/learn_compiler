# Research: sources/llvm-project/clang/test/CodeGenCXX/const-init-cxx11.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/const-init-cxx11.cpp`
Large C++11/20 constant-initialization suite covering constexpr aggregates/unions, base-class layouts, arrays, member pointers, lifetime-extended temporaries, non-literal constexpr constructors, virtual members, local constexpr vars, label-address folds, and dynamic destructor registration. Key namespaces include `StructUnion`, `BaseClass`, `Array`, `MemberPtr`, `LiteralReference`, `NonLiteralConstexpr`, `VirtualMembers`, `LocalVarInit`, and others; this is a direct integration test for constant evaluation, object layout, vtables, and init/destructor emission, with constant-vs-dynamic boundary mistakes the main risk.
