# Research: sources/llvm-project/clang/test/Sema/attr-mig.cpp

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-mig.cpp`
Purpose: C++ MIG test for virtual methods and C++11 attribute spelling. Important symbols are `MyServer::externalMethod`, invalid-return-type methods, and `cppAnnotatedMethodWithInvalidArgs`. Integration role: extends the C MIG checks into method declarations and attribute syntax variants. Study note: `IOReturn` is typedefed to `kern_return_t` to prove the return-type check follows aliases.
