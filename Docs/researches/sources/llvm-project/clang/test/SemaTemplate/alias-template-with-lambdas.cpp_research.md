# Research: sources/llvm-project/clang/test/SemaTemplate/alias-template-with-lambdas.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/alias-template-with-lambdas.cpp`
Large C++2c regression suite for alias templates whose bodies use lambda expressions, constrained generic lambdas, templated call operators, `requires`, and NTTP lambdas. `S<T>::type*`, `Meow`, `MeowMeow`, and the GH subnamespaces verify both successful instantiations and readable diagnostics when constraints on lambda call operators fail; several cases also stress defaulted NTTP lambdas and friendlier type extraction from closure expressions. Integration role is modern lambda+alias-template Sema; the main risks are constraint substitution bugs, crashes, or lost template argument context.
