# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-copyout-ast.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-copyout-ast.cpp`
Purpose: AST dump test for `copyout`, alias `pcopyout`, and alias `present_or_copyout`, with `zero` and `always/alwaysout` modifiers. Structure parallels the `copy` and `copyin` AST tests. Integration role: freezes AST emission for output-only data clauses in both template patterns and instantiations. Risk/study note: clause modifiers differ from sibling files; `zero` is specific here.
