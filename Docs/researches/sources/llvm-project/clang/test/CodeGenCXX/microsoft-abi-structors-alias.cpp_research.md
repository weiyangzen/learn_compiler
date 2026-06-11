# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-structors-alias.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-structors-alias.cpp`
Purpose: checks when ctor/dtor-related entry points may be emitted as aliases under the MS ABI, and when weak/templated cases block aliasing. Important symbols are `test2::B` aliasing its destructor entry to `A`’s, the weak template destructor in `test1`, and the explicit non-aliased weak-odr template dtor in `test3`. Integration role: exercises late codegen/mangling decisions around destructor entry points and COMDAT weakness; risk is incorrect alias formation for weak entities or template-instantiated vdtors, and study should compare the aliased concrete case with the deliberately non-aliased weak template case.
