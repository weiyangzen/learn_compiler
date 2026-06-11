# Research: sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-completeness-cferror.h

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaObjCXX/Inputs/nullability-completeness-cferror.h`
ObjC++ nullability-completeness input using `#pragma clang assume_nonnull` with a bridged `CFErrorRef` typedef and an out-parameter `func1(CFErrorRef *error)`. It targets how bridge attributes and assumed nonnull affect pointer completeness diagnostics.
