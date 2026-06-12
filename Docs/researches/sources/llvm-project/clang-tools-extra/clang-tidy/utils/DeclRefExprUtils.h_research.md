# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/DeclRefExprUtils.h

## Purpose
Declares helper APIs for finding declaration references and determining const-style usage of variables in clang ASTs.

## Important APIs/Data Structures
Exports `allDeclRefExprs` overloads for `Stmt` and `Decl`, `constReferenceDeclRefExprs`, `isOnlyUsedAsConst`, `isCopyConstructorArgument`, and `isCopyAssignmentArgument`. Return types use `llvm::SmallPtrSet<const DeclRefExpr *, 16>`.

## Control Flow
The header documents pointer indirection semantics for const-use analysis but contains no executable control flow.

## Dependencies
Includes Clang `ASTContext` and `Type`, plus LLVM `SmallPtrSet`.

## Integration Points
Part of `clangTidyUtils`; consumed by checks that need to inspect all uses of a declaration within a subtree.

## Risks
The `Indirections` parameter is subtle: callers must choose whether they are tracking mutation of the pointer variable itself or its pointee. Misuse can make checks too strict or too permissive.

## Test/Build Signals
Compilation validates declarations. Functional signals are downstream tests of checks using these utilities.
