# Research: sources/llvm-project/clang/test/SemaTemplate/overload-candidates.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/overload-candidates.cpp`
Diagnostic-focused suite for rejected function template candidates. It covers conflicting deduction (`min`), missing explicit template args (`dyn_cast`), invalid template-template / NTTP args (`get`), substitution failures (`get_type`), member template candidates, and `enable_if`-style rejection diagnostics in multiple formulations. Integration role is user-facing candidate-note quality during overload resolution; risk is message drift.
