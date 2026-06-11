# Research: sources/llvm-project/clang/test/CodeGen/windows-seh-EHa-CppCatchDotDotDot.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/windows-seh-EHa-CppCatchDotDotDot.cpp`
Large SEH/C++ EH interop regression under `-fasync-exceptions -fcxx-exceptions -fms-extensions`, checking `catch(...)`, nested throws, and `__try/__except` interaction. Key symbols are `crash`, `bar`, `main`, `NullPtr`, and the checked `llvm.seh.try/scope` intrinsics; integration role is funclet formation and async exception unwinding, with high brittleness because exact EH IR structure is heavily target- and optimizer-dependent.
