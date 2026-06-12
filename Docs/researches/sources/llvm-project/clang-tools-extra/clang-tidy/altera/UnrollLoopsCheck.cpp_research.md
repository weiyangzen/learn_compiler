# Research: sources/llvm-project/clang-tools-extra/clang-tidy/altera/UnrollLoopsCheck.cpp

## Purpose
recommends loop unroll directives or partial unrolling when full unrolling is unsafe or too large.

## Important APIs/Data Structures
- `UnrollLoopsCheck`
- `UnrollLoopsCheck::UnrollLoopsCheck`
- `UnrollLoopsCheck::registerMatchers`
- `UnrollLoopsCheck::check`
- `UnrollLoopsCheck::unrollType`
- `UnrollLoopsCheck::hasKnownBounds`
- `UnrollLoopsCheck::getCondExpr`
- `UnrollLoopsCheck::hasLargeNumIterations`
- `UnrollLoopsCheck::extractValue`
- `UnrollLoopsCheck::exprHasLargeNumIterations`
- `UnrollLoopsCheck::storeOptions`
- `MaxLoopIterations`

Diagnostics and rewrite messages:
- `kernel performance could be improved by unrolling this loop with a`
- `loop likely has a large number of iterations and thus`
- `full unrolling requested, but loop bounds may not be known; to`
- `full unrolling requested, but loop bounds are not known; to`

## Control Flow
The check registers AST matchers for the target pattern, binds key AST nodes by name, and receives each match in `check()`. The callback verifies semantic and source-location guards, constructs diagnostics, and attaches fix-it edits where the source range is safe.

## Dependencies
Direct includes: `"UnrollLoopsCheck.h"`, `"clang/AST/APValue.h"`, `"clang/AST/ASTContext.h"`, `"clang/AST/ASTTypeTraits.h"`, `"clang/AST/OperationKinds.h"`, `"clang/AST/ParentMapContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `<cmath>`.

## Integration Points
Compiled into the `altera` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
matcher precision is the main risk: broad patterns cause noise and narrow patterns miss real cases.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `altera-unroll-loops` should cover positive matches, negative matches, and diagnostic wording. Option tests should cover default and non-default configuration serialization.
