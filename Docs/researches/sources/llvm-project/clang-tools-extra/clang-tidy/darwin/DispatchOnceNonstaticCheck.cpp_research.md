# Research: sources/llvm-project/clang-tools-extra/clang-tidy/darwin/DispatchOnceNonstaticCheck.cpp

## Purpose
Provides implementation for `DispatchOnceNonstaticCheck` in the Darwin-specific clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `DispatchOnceNonstaticCheck`, `DispatchOnceNonstaticCheck::registerMatchers`, `DispatchOnceNonstaticCheck::check`; matcher bindings: `non-static-var`, `ivar`; diagnostics include: `dispatch_once_t variables must have static or global storage`; `dispatch_once_t variables must have`.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`; diagnostics may attach fix-it edits.

## Dependencies
includes `"DispatchOnceNonstaticCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/AST/Decl.h"`, `"clang/AST/DeclObjC.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/ASTMatchers/ASTMatchers.h"`, `"clang/Basic/Diagnostic.h"`; namespace context `clang::tidy::darwin`; Clang AST matcher engine.

## Integration Points
Compiled with the paired header `DispatchOnceNonstaticCheck.h` and registered through the owning `darwin` clang-tidy module.

## Risks
fix-it ranges depend on exact token locations and can be unsafe in macros or unusual formatting; type/name string matching can miss typedefs, aliases, or wrappers; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `darwin` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; fix-it output checks, including macro/no-fix cases.
