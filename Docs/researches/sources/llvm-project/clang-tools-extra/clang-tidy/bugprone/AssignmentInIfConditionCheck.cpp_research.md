# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/AssignmentInIfConditionCheck.cpp

## Purpose
reports assignment expressions nested inside `if` conditions.

## Important APIs/Data Structures
- `Visitor : RecursiveASTVisitor`
- `ConditionVisitor : RecursiveASTVisitor`
- `AssignmentInIfConditionCheck::registerMatchers`
- `AssignmentInIfConditionCheck::check`
- `Visitor`
- `VisitIfStmt`
- `ConditionVisitor`
- `TraverseLambdaExpr`
- `TraverseRequiresExpr`
- `VisitBinaryOperator`
- `VisitCXXOperatorCallExpr`
- `AssignmentInIfConditionCheck::report`
- `getOperatorLoc`

Diagnostics and rewrite messages:
- `an assignment within an 'if' condition is bug-prone`
- `if it should be an assignment, move it out of the 'if' condition`
- `if it is meant to be an equality check, change '=' to '=='`

## Control Flow
The check matches the translation unit and then uses recursive AST visitors to walk the relevant subtree, deliberately skipping constructs where nested code should not be analyzed as part of the enclosing condition.

## Dependencies
Direct includes: `"AssignmentInIfConditionCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/AST/RecursiveASTVisitor.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`.

## Integration Points
Compiled into the `bugprone` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
matcher precision is the main risk: broad patterns cause noise and narrow patterns miss real cases.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `bugprone-assignment-in-if-condition` should cover positive matches, negative matches, and diagnostic wording.
