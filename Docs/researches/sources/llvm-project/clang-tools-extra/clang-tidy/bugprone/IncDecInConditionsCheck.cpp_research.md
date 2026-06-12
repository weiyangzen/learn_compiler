# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/IncDecInConditionsCheck.cpp

## Purpose
Implements detection of pre/post increment or decrement inside conditions where the same variable is referenced elsewhere in the same condition, a pattern that is easy to misread and can produce order-of-evaluation surprises.

## Important APIs/Data Structures
Uses matcher bindings `operator`, `operand`, `parent`, and `second`. It imports `../utils/Matchers.h` for `isStatementIdenticalToBoundNode` to correlate the incremented/decremented expression with a later reference.

## Control Flow
`registerMatchers` builds condition-context matchers for `if`, loop, conditional, and logical expression parents, then finds unary increment/decrement operators whose operand is also referenced in the same enclosing condition. `check` emits a primary warning at the operator and a note at the second reference.

## Dependencies
Depends on `ASTContext`, `ASTMatchFinder`, and clang-tidy matcher utilities. The analysis is syntactic and uses AST node identity rather than dataflow.

## Integration Points
Integrated as an AST matcher check for condition expressions. It relies on clang-tidy diagnostics and notes but does not provide fix-its because a safe rewrite depends on user intent.

## Risks
False positives can occur when the expression is intentional and sequencing is understood. False negatives are possible when the same storage is reached through aliases or more complex member/subscript expressions not identical at the AST node level.

## Test/Build Signals
Tests should include prefix and postfix forms, `if`/`while`/`for`/logical operators, references before and after the inc/dec, distinct variables, and nested conditions. Build signals include matcher utility compatibility.
