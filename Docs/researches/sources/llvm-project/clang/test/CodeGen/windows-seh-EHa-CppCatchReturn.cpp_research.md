# Research: sources/llvm-project/clang/test/CodeGen/windows-seh-EHa-CppCatchReturn.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/windows-seh-EHa-CppCatchReturn.cpp`
Focused SEH regression for a `catch(...) { return; }` path and an unreachable-after-`noreturn` destructor scope. `foo`, `qux`, `bar`, and `baz` exercise whether `llvm.seh.scope.begin/end` are emitted only where needed; integration role is cleanup generation, with study notes around intentional omission of `scope.end` on unreachable paths.
