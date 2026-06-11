# Research: sources/llvm-project/clang/test/CodeGen/complex-math-mixed.c

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/complex-math-mixed.c`
- Purpose: checks mixed arithmetic between floating complex values and `int`, especially that addition/subtraction/multiplication use scalar promotion to the real floating type rather than promoting the `int` all the way to complex except where division requires it.
- Important symbols/configuration: functions cover `float _Complex` and `double _Complex` for `+ - * /` in both operand orders; AST check explicitly rejects `FloatingRealToComplex`.
- Dependencies/integration/risk/study notes: integrates semantic conversions with backend lowering; key behavioral split is `complex / int` lowered as lane-wise scalar division, while `int / complex` calls `__divsc3` or `__divdc3`; good study file for “usual arithmetic conversions” with complex operands.
