# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/PointerSubChecker.cpp

Source group: `group-004995-03164a6d1085`
Grouped report: `Docs/researches/groups/group-004995-03164a6d1085_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/PointerSubChecker.cpp`
- Purpose: checker for subtracting pointers that do not point into the same array/object region.
- Important symbols: `checkPreStmt(const BinaryOperator *)`, bug message `Msg_MemRegionDifferent`.
- Integration role: pre-statement check for `BO_Sub`; compares operand regions and suppresses cases that are identical, symbolic/unknown, or obvious one-past patterns like `(&x + 1) - &x`.
- Risks: only uses region identity and simple `ElementRegion` relationships; symbolic bases are treated as too uncertain to diagnose.
- Study notes: when different concrete declarations back the operands, the report adds left/right notes identifying the relevant array or object declarations.
