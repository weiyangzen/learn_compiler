# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-copyin-ast.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-copyin-ast.cpp`
Purpose: AST dump test for `copyin`, alias `pcopyin`, and alias `present_or_copyin`, especially `readonly` and `always/alwaysin` modifiers. `NormalUses` and `TemplUses` mirror the structure of the `copy` AST test. Integration role: verifies clause node spelling, modifier capture, dependent/instantiated array section expressions, and PCH stability. Risk/study note: modifier-set differences from `copy` are the main semantic detail embedded in AST expectations.
