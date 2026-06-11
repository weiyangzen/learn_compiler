# Research: sources/llvm-project/clang/test/SemaCXX/return-noreturn.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/return-noreturn.cpp`
Large CFG / warning-analysis regression suite showing that `[[noreturn]]`-style destructors affect control-flow and missing-return diagnostics. Key symbols are `pr6884_abort_struct`, `other`, the many `abort_struct_complex_cfgs::*` functions, plus later ternary/logical-expression, lambda, and function-try-block cases. Integration role is return-path analysis over implicit destructor edges; risk is subtle CFG modeling, especially for temporaries, conditionals, and delete-induced destruction.
