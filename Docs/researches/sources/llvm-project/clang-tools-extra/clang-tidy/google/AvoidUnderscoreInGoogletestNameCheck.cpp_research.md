# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/AvoidUnderscoreInGoogletestNameCheck.cpp

## Purpose
Provides implementation for `AvoidUnderscoreInGoogletestNameCheck` in the Google style clang-tidy area.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `AvoidUnderscoreInGoogletestNameCallback`, `AvoidUnderscoreInGoogletestNameCheck`, `AvoidUnderscoreInGoogletestNameCheck::registerPPCallbacks`; diagnostics include: `avoid using \`; language gate: C++.

## Control Flow
Clang-tidy calls `registerPPCallbacks` during the check lifecycle; preprocessor callbacks supplement or replace AST matching.

## Dependencies
includes `<string>`, `"AvoidUnderscoreInGoogletestNameCheck.h"`, `"clang/AST/ASTContext.h"`, `"clang/Frontend/CompilerInstance.h"`, `"clang/Lex/MacroArgs.h"`, `"clang/Lex/PPCallbacks.h"`, `"clang/Lex/Preprocessor.h"`; namespace context `clang::tidy::google::readability`; source-manager/lexer APIs; preprocessor callbacks.

## Integration Points
Compiled with the paired header `AvoidUnderscoreInGoogletestNameCheck.h` and registered through the owning `google` clang-tidy module.

## Risks
macro handling is a false-positive/false-negative boundary.

## Test/Build Signals
successful compilation in the `google` clang-tidy module; preprocessor callback tests using macro/comment input; language-mode gating checks.
