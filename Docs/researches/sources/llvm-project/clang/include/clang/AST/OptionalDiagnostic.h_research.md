# Research: sources/llvm-project/clang/include/clang/AST/OptionalDiagnostic.h

Source group: `group-004773-942805d85e8c`
Grouped report: `Docs/researches/groups/group-004773-942805d85e8c_research.md`

## `sources/llvm-project/clang/include/clang/AST/OptionalDiagnostic.h`
Small wrapper around `PartialDiagnostic *` that makes emission optional without branching at each call site. Generic `operator<<` forwards only when `Diag` is non-null, with special overloads for `APSInt`, `APFloat`, and `APFixedPoint` that stringify through LLVM buffers. Dependencies are `APValue.h`, `PartialDiagnostic`, and LLVM numeric/string utilities. Risk: formatting is lossy by design for floats, and the class only suppresses emission work at the outer layer, not expensive argument construction done before insertion.
