# Research: sources/llvm-project/clang/test/CodeGenCXX/dependent-type-member-pointer.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dependent-type-member-pointer.cpp`
Purpose: crash/regression test for forming a dependent pointer-to-member inside a class template. Important symbols are `contentmap<T>::InitDataMap`, `InitMember`, and `SizeHolder`; there are no IR checks, only “verify no diagnostics.” Integration role: parser/sema/codegen stability for dependent member-pointer expressions.
