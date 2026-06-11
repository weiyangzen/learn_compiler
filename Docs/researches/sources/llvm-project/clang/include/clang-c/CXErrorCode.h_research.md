# Research: sources/llvm-project/clang/include/clang-c/CXErrorCode.h

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/include/clang-c/CXErrorCode.h`
Defines the shared libclang error enum `CXErrorCode` with success, generic failure, crash, invalid arguments, and AST read error. This is small but ABI-central because many C APIs return or embed these codes. Study note: comments explicitly reserve future non-zero values as errors.
