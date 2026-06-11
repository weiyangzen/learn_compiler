# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/SMTConv.h

Source group: `group-004816-ec8260c3fce2`
Grouped report: `Docs/researches/groups/group-004816-ec8260c3fce2_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/SMTConv.h`
Purpose: translates analyzer symbolic expressions and types into LLVM SMT API expressions and sorts. Important symbols/configuration: sort builders, unary/binary op translation, cast translation, `getExpr`, `getZeroExpr`, `getRangeExpr`, APSInt type recovery/fixing, and integer/float/pointer implicit conversion routines. Dependencies: Clang AST `QualType`, symbolic-expression classes, `APSIntType`, and `llvm::SMTAPI`. Integration role: shared low-level encoding layer used by SMT constraint solving to preserve C/C++ typing and promotion semantics as closely as practical. Risks: many cases end in `llvm_unreachable`, so unsupported symbolic shapes or type combinations are hard failures in debug/assert-enabled builds; comments admit several approximations, especially pointer compatibility and missing semantic helpers from Sema; boolean/integer width repair around 1-bit values is delicate. Study notes: the most important functions are `getSymExpr`, `doIntTypeConversion`, and `fromCast`; they embody the analyzer’s SMT semantic model.
