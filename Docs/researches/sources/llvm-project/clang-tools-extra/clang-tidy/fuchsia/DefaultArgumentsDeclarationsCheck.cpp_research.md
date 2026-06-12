# Research: sources/llvm-project/clang-tools-extra/clang-tidy/fuchsia/DefaultArgumentsDeclarationsCheck.cpp

## Purpose
Provides implementation for `DefaultArgumentsDeclarationsCheck` in the Fuchsia platform clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `DefaultArgumentsDeclarationsCheck`, `DefaultArgumentsDeclarationsCheck::registerMatchers`, `DefaultArgumentsDeclarationsCheck::check`; matcher bindings: `decl`; diagnostics include: `declaring a parameter with a default argument is disallowed`; language gate: C++.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`; diagnostics may attach fix-it edits.

## Dependencies
includes `"DefaultArgumentsDeclarationsCheck.h"`, `"clang/Lex/Lexer.h"`; namespace context `clang::tidy::fuchsia`; source-manager/lexer APIs.

## Integration Points
Compiled with the paired header `DefaultArgumentsDeclarationsCheck.h` and registered through the owning `fuchsia` clang-tidy module.

## Risks
fix-it ranges depend on exact token locations and can be unsafe in macros or unusual formatting; macro handling is a false-positive/false-negative boundary; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `fuchsia` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; fix-it output checks, including macro/no-fix cases; language-mode gating checks.
