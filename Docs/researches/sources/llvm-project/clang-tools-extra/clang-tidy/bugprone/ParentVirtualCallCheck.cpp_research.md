# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ParentVirtualCallCheck.cpp

## Purpose
Implements detection of qualified virtual calls that name a grandparent/base class even though an intermediate parent overrides the member, suggesting that the qualifier probably targets the wrong override.

## Important APIs/Data Structures
Uses `BasesVector`, `isParentOf`, `getParentsByGrandParent`, `getNameAsString`, and `getExprAsString`. Match bindings include `member`, `thisType`, and `castToType`.

## Control Flow
`registerMatchers` finds qualified virtual member calls on `this` where an implicit cast changes the this pointer type. `check` ignores direct parent calls, finds intermediate parent classes that override the member, constructs a human-readable candidate list, and emits a diagnostic with a fix-it when exactly one non-template parent is the likely target.

## Dependencies
Depends on `ASTContext`, `ASTMatchFinder`, `Tooling/FixIt`, `STLExtras`, and `SmallVector`. It uses C++ inheritance metadata, virtual method correspondence, qualifier source ranges, and source text extraction.

## Integration Points
Integrated as an AST/fix-it check for C++ class hierarchies. It relies on Clang semantic relationships between overrides rather than only name spelling.

## Risks
Multiple inheritance and templates complicate suggested fixes; the implementation only auto-fixes a single non-template candidate. Source text normalization removes whitespace, which is useful for diagnostics but not a full semantic print of all expressions.

## Test/Build Signals
Tests should cover direct parent calls, grandparent calls with one or multiple intermediate overrides, templates, typedef/using-qualified bases, multiple inheritance, non-virtual calls, and fix-it replacement. Build signals include override correspondence and tooling fix-it APIs.
