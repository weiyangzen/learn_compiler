# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-ast.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-ast.cpp`
Purpose: AST regression test for OpenACC combined constructs `parallel loop`, `serial loop`, and `kernels loop`, including nesting with inner `loop` directives and range-for support. `NormalFunc` and `TemplFunc<T>` verify both template patterns and instantiations. Dependencies: AST dump, PCH replay, and C++ range-for parsing. Integration role: anchors how combined constructs are represented as `OpenACCCombinedConstruct` and how inner loops record parentage. Risk/study note: parent annotation text (`parent: serial loop`, etc.) and range-for AST shapes are likely failure points when OpenACC AST classes evolve.
