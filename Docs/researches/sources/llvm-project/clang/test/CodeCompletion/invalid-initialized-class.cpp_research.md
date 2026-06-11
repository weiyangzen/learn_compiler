# Research: sources/llvm-project/clang/test/CodeCompletion/invalid-initialized-class.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/invalid-initialized-class.cpp`
Recovery test that member completion on an object variable still works even if its initialization is invalid or missing. `Foo` has member `abc`, and both `Foo foo; foo.` and `Foo foo = garbage(); foo.` should complete `abc` despite surrounding semantic errors.
