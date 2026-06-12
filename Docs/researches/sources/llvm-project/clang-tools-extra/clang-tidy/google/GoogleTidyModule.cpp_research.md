# Research: sources/llvm-project/clang-tools-extra/clang-tidy/google/GoogleTidyModule.cpp

## Purpose
Registers the Google style clang-tidy module and maps public check names to implementation classes.

## Important APIs/Data Structures
Important API/data-structure surface includes symbols: `GoogleModule`; options: `google-readability-braces-around-statements.ShortStatementLines`, `google-readability-function-size.StatementThreshold`, `google-readability-namespace-comments.ShortNamespaceLines`, `google-readability-namespace-comments.SpacesBeforeComments`.

## Control Flow
Module construction is static: clang-tidy loads the registry entry, calls `addCheckFactories`, and registers these check names: `google-module`.

## Dependencies
includes `"../ClangTidy.h"`, `"../ClangTidyModule.h"`, `"../misc/AnonymousNamespaceInHeaderCheck.h"`, `"../misc/ExplicitConstructorCheck.h"`, `"../modernize/AvoidCStyleCastCheck.h"`, `"../readability/BracesAroundStatementsCheck.h"`, `"../readability/FunctionSizeCheck.h"`, `"../readability/NamespaceCommentCheck.h"`, `"AvoidNSObjectNewCheck.h"`, `"AvoidThrowingObjCExceptionCheck.h"`, `"AvoidUnderscoreInGoogletestNameCheck.h"`, `"DefaultArgumentsCheck.h"`; namespace context `clang::tidy`, `google`.

## Integration Points
Exposes clang-tidy check/module names `google-module` to the registry.

## Risks
matcher scope must balance guideline coverage against noisy diagnostics on intentional low-level code.

## Test/Build Signals
successful compilation in the `google` clang-tidy module; option round-trip and behavior tests for `google-readability-braces-around-statements.ShortStatementLines`, `google-readability-function-size.StatementThreshold`, `google-readability-namespace-comments.ShortNamespaceLines`, `google-readability-namespace-comments.SpacesBeforeComments`.
