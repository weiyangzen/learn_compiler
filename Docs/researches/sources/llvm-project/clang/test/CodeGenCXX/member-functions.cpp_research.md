# Research: sources/llvm-project/clang/test/CodeGenCXX/member-functions.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/member-functions.cpp`
Baseline member-function codegen test for ordinary methods, varargs methods, inline members, static members, virtual members, constructors/destructors, and overloaded operators on Darwin x86_64. Symbols `C`, `S`, `T`, and the test functions check correct mangling, call style, and `linkonce_odr` emission for inline definitions; the risk area is routine ABI/mangling drift rather than complex semantics.
