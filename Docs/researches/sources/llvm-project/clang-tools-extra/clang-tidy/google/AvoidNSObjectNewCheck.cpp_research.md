# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/AvoidNSObjectNewCheck.cpp

## Purpose
Provides implementation for `AvoidNSObjectNewCheck` in the Google style clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `AvoidNSObjectNewCheck`, `AvoidNSObjectNewCheck::registerMatchers`, `AvoidNSObjectNewCheck::check`; matcher bindings: `new_call`, `new_override`; diagnostics include: `do not create objects with +new`; `classes should not override +new`; language gate: Objective-C.

## Control Flow
Clang-tidy calls `registerMatchers`, `check` during the check lifecycle; bound nodes are read from `MatchResult` in `check`; diagnostics may attach fix-it edits.

## Dependencies
includes `"AvoidNSObjectNewCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/ASTMatchers/ASTMatchFinder.h"`, `"clang/Basic/LangOptions.h"`, `"clang/Basic/SourceLocation.h"`, `"clang/Basic/SourceManager.h"`, `"clang/Lex/Lexer.h"`, `"llvm/Support/FormatVariadic.h"`, `<string>`, `<utility>`; namespace context `clang::tidy::google::objc`; Clang AST matcher engine; source-manager/lexer APIs.

## Integration Points
Compiled with the paired header `AvoidNSObjectNewCheck.h` and registered through the owning `google` clang-tidy module.

## Risks
fix-it ranges depend on exact token locations and can be unsafe in macros or unusual formatting; macro handling is a false-positive/false-negative boundary; diagnostics depend on expected bound-node combinations.

## Test/Build Signals
successful compilation in the `google` clang-tidy module; lit tests asserting expected diagnostics for each matcher binding; fix-it output checks, including macro/no-fix cases; language-mode gating checks.
