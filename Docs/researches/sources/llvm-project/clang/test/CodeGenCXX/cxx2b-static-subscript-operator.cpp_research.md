# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx2b-static-subscript-operator.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2b-static-subscript-operator.cpp`
Purpose: companion test for static `operator[]`. Important symbols are `Functor`, `FunctorConsteval/Constexpr`, `DepFunctor`, and callers using object, temporary, qualified, and returned-object syntax; checks confirm all lower to direct static calls. Risk is mostly overload resolution and syntax desugaring, not complex IR shape.
