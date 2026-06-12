# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/AssignmentInSelectionStatementCheck.cpp

Purpose
- Implements `bugprone-assignment-in-selection-statement`, a clang-tidy check that warns when assignment expressions can determine selection/control flow conditions.
- Covers `if`, `while`, `do`, `for`, ternary/binary conditional operators, and logical `&&`/`||` operands where a propagated condition value originates from `=`.

Important APIs/data structures
- Defines local AST helpers `ConditionValueCanPropagateFrom`, `conditionValueCanPropagateFrom`, and `ignoringImplicitAsWritten`.
- Uses `mapAnyOf`, `hasCondition`, `binaryOperation(hasOperatorName("="))`, `conditionalOperator`, `binaryConditionalOperator`, and `binaryOperator` matchers.
- Uses `llvm::TypeSwitch` to translate matched parent statement kinds into user-facing diagnostic text and operator locations.

Control flow
- `registerMatchers()` builds matchers for direct assignments, parenthesized assignments, and assignments embedded through comma or conditional operators whose value propagates to the condition.
- It binds the assignment as `assignment` and the enclosing selection/logical expression as `parent`.
- `check()` retrieves both bindings, determines whether the assignment is in a control-statement condition, ternary condition, or logical operand, then emits a warning plus two explanatory notes.

Dependencies
- Depends on Clang AST matcher APIs, `clang/AST/IgnoreExpr.h`, `clang/AST/StmtVisitor.h`, and LLVM `TypeSwitch`.
- The header exposes only the `ClangTidyCheck` overrides; all custom matcher logic is private to this translation unit.

Integration points
- Registered in `BugproneTidyModule.cpp` under `bugprone-assignment-in-selection-statement` and compiled through the bugprone `CMakeLists.txt`.
- Intended to supersede/narrow older assignment-in-condition style checks by covering more selection contexts.

Risks
- The propagation matcher intentionally follows only comma and conditional operators, so future expression forms that propagate condition values would need explicit support.
- Parentheses are treated as a signal of intentionality only for the simple control-statement case; subtle formatting changes can affect diagnostics.
- Overloaded assignment operators are handled through `binaryOperation`, so operator location selection must remain valid for both `BinaryOperator` and `CXXOperatorCallExpr`.

Test/build signals
- Build requires clang AST matchers and tidy infrastructure; no standalone runtime behavior.
- Tests should cover plain assignments, parenthesized assignments, comma expressions, ternary conditions, logical operands, overloaded operators, macro/source ranges, and note text.
