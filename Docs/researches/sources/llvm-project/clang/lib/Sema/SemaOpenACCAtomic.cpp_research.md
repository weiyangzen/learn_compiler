# Research: sources/llvm-project/clang/lib/Sema/SemaOpenACCAtomic.cpp

Source group: `group-004977-dc6438578184`
Grouped report: `Docs/researches/groups/group-004977-dc6438578184_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaOpenACCAtomic.cpp`

- Purpose: semantic validation for the OpenACC `atomic` associated statement. `SemaOpenACC::CheckAtomicAssociatedStmt` is the file entry point and delegates to the local `AtomicOperandChecker`.
- Important symbols:
  - `AtomicOperandChecker`: owns directive kind, source location, and associated stmt; centralizes validation and diagnostics.
  - `CheckRead`, `CheckWrite`, `CheckUpdate`, `CheckCapture`: implement per-atomic-kind grammar checks.
  - `GetUnaryOperatorInfo` / `GetBinaryOperatorInfo`: normalize both builtin operators and `CXXOperatorCallExpr` overloads into common internal forms.
  - `CheckIncDecAssignCompoundAssign`, `CheckAssignmentWithBinOpOnRHS`, `CheckVarRefsSame`: enforce OpenACC expression-shape rules and cross-statement consistency for `capture`.
  - `getRecoveryExpr`: emits `RecoveryExpr` when `RecoveryAST` is enabled, reducing duplicate template-instantiation diagnostics.
- Dependencies/configuration:
  - Uses Clang AST nodes (`UnaryOperator`, `BinaryOperator`, `CXXOperatorCallExpr`, `RecoveryExpr`, `CompoundStmt`) and `DiagnosticSema` diagnostics.
  - Uses AST profiling (`Expr::Profile`, `FoldingSetNodeID`) for structural equality of `x` operands instead of simple source-text comparison.
  - Explicitly tolerates instantiation-dependent types/expressions to defer failures in templates.
- Integration role:
  - Sits after parsing and before AST is considered semantically valid for OpenACC atomic constructs.
  - Produces precise diagnostics plus recovery nodes so later semantic phases can proceed.
- Risks:
  - Operator support is hardcoded; new OpenACC-legal forms or new AST spellings must be added in multiple switches.
  - Structural equality via canonical profiling is stronger than textual matching but may still be subtle around overloaded operators or semantically equivalent-but-differently-formed expressions.
  - `capture` validation is complex and branchy; regressions are likely when extending grammar.
- Study notes:
  - Read `IDACInfo` first; it is the internal model for allowed atomic expression families.
  - The code distinguishes `scalar expression` vs `lvalue scalar variable` carefully; many diagnostics flow from `CheckOperandExpr` and `CheckOperandVariable`.
  - Compound `capture` has two accepted two-statement patterns: `v = x; x op= expr`-style and `x op= expr; v = x`-style, enforced by matching the shared `x`.
