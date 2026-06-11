# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/BitwiseShiftChecker.cpp

Source group: `group-004989-3132de128993`
Grouped report: `Docs/researches/groups/group-004989-3132de128993_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/BitwiseShiftChecker.cpp`
- Purpose: path-sensitive checker for undefined or suspicious bit-shift operations.
- Important symbols/configuration: `BitwiseShiftValidator` handles checks for overshift, negative operands, and signed-left-shift overflow; note tags summarize assumptions like non-negativity and RHS upper bounds; checker option `Pedantic` enables pre-C++20 extra checks on negative left operands and signed overflow.
- Dependencies: AST type-width queries, analyzer bug reporting/state constraints, `FormatVariadic`.
- Integration role: pre-statement checker for `BO_Shl`/`BO_Shr`, contributing UB diagnostics and path refinements.
- Risks: logic intentionally changes from C++20 onward; overflow reasoning for left shift only handles concrete signed left operands; assumption reporting is concise but not exhaustive.
- Study notes: the checker splits “language UB rules” from “practical assumptions”, e.g. right operand `< bitwidth` is always enforced, while left-operand negativity is only considered under pedantic pre-C++20 rules.
