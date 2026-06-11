# Research: sources/llvm-project/clang/test/SemaTemplate/class-template-spec.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/class-template-spec.cpp`
Broad explicit/partial specialization test file. It covers forward-declared and defined explicit specializations, incomplete specialization use, specialization syntax errors, namespace qualification rules, illegal specialization of template-template parameters, nested partial specializations, dependent partial-ordering cases, and alias-template-driven integer-sequence construction. Integration-wise it is a major correctness suite for specialization declaration/definition rules; the main risks are scope mistakes, redefinition acceptance, and wrong partial ordering with dependent NTTP types.
