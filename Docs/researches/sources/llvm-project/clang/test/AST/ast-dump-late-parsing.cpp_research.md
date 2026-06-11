# Research: sources/llvm-project/clang/test/AST/ast-dump-late-parsing.cpp

Source group: `group-005017-87b6d30f72cd`
Grouped report: `Docs/researches/groups/group-005017-87b6d30f72cd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-late-parsing.cpp`
- Purpose: verifies that delayed template parsing still preserves FP-feature annotations in AST dumps.
- Important symbols/configuration: under `-fdelayed-template-parsing`, the templated `func_22` and instantiated `func_23` mirror the FP-feature expectations from `ast-dump-fpfeatures.cpp`, including `FPContractMode=1`, `ConstRoundingMode=downward`, and `MathErrno=1`.
- Integration/risk/study notes: this specifically guards interaction between late parsing and semantic pragma state. Risk is template bodies being parsed later without the original FP environment.
