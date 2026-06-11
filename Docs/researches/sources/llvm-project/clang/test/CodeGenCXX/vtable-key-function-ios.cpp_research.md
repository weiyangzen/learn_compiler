# Research: sources/llvm-project/clang/test/CodeGenCXX/vtable-key-function-ios.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-key-function-ios.cpp`
Purpose: similar ordering/key-function regression suite, but on Apple Darwin and GNU-like Windows/Cygwin targets where RTTI linkage differs by platform. Important symbols are `Test0*`-`Test3*`, `typeid`, and the split `CHECK-UNIX` vs `CHECK-MINGW` expectations for `_ZTI*`. Dependencies are Itanium ABI, Mach-O/MinGW linkage conventions, and late linkage rewriting. Study note: the core lesson is that identical C++ source can still demand platform-specific RTTI linkage even when vtable conclusions match.
