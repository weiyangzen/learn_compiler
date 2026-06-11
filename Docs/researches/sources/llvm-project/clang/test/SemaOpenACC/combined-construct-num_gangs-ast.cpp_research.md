# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-num_gangs-ast.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-num_gangs-ast.cpp`
Purpose: AST/FileCheck coverage for `num_gangs` expressions on combined loops. Important symbols/config: function-returning integral types, `CorrectConvert`, template `TemplUses(T,U)`, dependent `U::value`, and instantiated `HasInt` conversion cases. Dependencies/integration: checks AST capture of multiple `num_gangs` operands for `parallel loop`, single operand for `kernels loop`, and user-defined/integer conversions after substitution. Risks/study notes: useful for observing that the AST stores source expressions, not pre-folded canonical integers.
