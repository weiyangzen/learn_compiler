# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/DeclRefExprUtils.cpp

## Purpose
Implements utilities for collecting `DeclRefExpr` uses and classifying whether references to a variable are used only in const/non-mutating ways.

## Important APIs/Data Structures
Exports `allDeclRefExprs` overloads, `constReferenceDeclRefExprs`, `isOnlyUsedAsConst`, `isCopyConstructorArgument`, and `isCopyAssignmentArgument`. Internal logic includes an AST matcher `doesNotMutateObject`, overload helpers such as `findConstOverload`, `isLikelyShallowConst`, and set helpers for comparing `SmallPtrSet`s.

## Control Flow
The const-use matcher walks upward from a `DeclRefExpr` through parent expressions, tracking pointer indirection levels. It accepts uses that add const, convert to rvalues, call const/static methods, or call non-const methods with matching const overloads whose return value is not used mutably. It rejects unknown casts, mutable reference bindings, friend/nonmember operators, and unanalyzed operators. Public collection functions run AST matchers over a statement or declaration and compare all uses against non-mutating uses.

## Dependencies
Depends on `DeclRefExprUtils.h`, local `Matchers.h`, Clang AST/ASTMatchers APIs, C++ method/constructor/operator metadata, and LLVM `SmallPtrSet`.

## Integration Points
Used by checks that propose const references or need to reason about whether a variable is modified. Copy constructor/assignment helpers integrate with checks that distinguish copying from mutation.

## Risks
The analysis is conservative and parent-walk based. It intentionally bails out on many constructs, which reduces false positives but can miss valid const-only cases. The shallow-const heuristic assumes const and non-const overloads have equivalent semantics, which is common but not guaranteed.

## Test/Build Signals
Build signal comes from `clangTidyUtils`. Behavioral coverage should come from consumer checks involving constness, copy arguments, overloaded operators, pointers, references, and member calls.
