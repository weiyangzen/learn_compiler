# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx2b-static-call-operator.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx2b-static-call-operator.cpp`
Purpose: validates C++23 static call operators on classes and lambdas, plus constexpr/consteval and dependent cases. Important symbols are `Functor`, `GetALambda`, `FunctorConsteval/Constexpr`, `DepFunctor`, `dep_lambda*`, and `__unique`; checks ensure calls resolve as plain static function calls regardless of object syntax. Study note: good reference for how object syntax is desugared away when the call operator is static.
