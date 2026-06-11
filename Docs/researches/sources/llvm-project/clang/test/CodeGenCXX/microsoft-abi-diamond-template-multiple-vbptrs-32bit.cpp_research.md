# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-diamond-template-multiple-vbptrs-32bit.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-diamond-template-multiple-vbptrs-32bit.cpp`
A regression test for `EmitNullBaseClassInitialization` on 32-bit MSVC layouts with multiple vbptrs in diamond and tri-diamond inheritance, both template and non-template. Constructors for `Derived`, `DerivedWithData`, `TriDerived*`, and concrete non-template cases verify that zero-initialization skips vbptr regions and only memsets actual data members; risk is negative-size/gap calculation bugs in constructor zero-init slicing.
