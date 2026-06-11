# Research: sources/llvm-project/clang/test/Analysis/NewDeleteLeaks.cpp

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/NewDeleteLeaks.cpp`
Focused tests for leak diagnostics and `NoOwnershipChangeVisitor` notes. It contrasts cases where memory is passed to functions that might free/deallocate/store it with cases where no such ownership intent exists, plus protobuf special-case escaping and symbol-lifetime reporting through lazy compound values. Integration role is both bug detection and note-generation policy validation across `cplusplus.NewDeleteLeaks` and `unix.Malloc`.
