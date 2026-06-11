# Research: sources/llvm-project/clang/test/CodeGenCXX/copy-constructor-elim-2.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/copy-constructor-elim-2.cpp`
Pre-/post-C++17 copy-elision boundary test for returned temporaries, virtual-base construction from conversion results, a non-elidable member expression, and an elidable call that is not modeled as a copy ctor. Key namespaces are `no_elide_base`, `PR8683`, `PR12139`, and `ElidableCallIsNotCopyCtor`; the risk is guaranteeing elision too early or materializing copies that standards/ABI no longer require.
