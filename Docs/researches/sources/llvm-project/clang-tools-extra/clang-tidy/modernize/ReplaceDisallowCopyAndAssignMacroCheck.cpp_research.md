# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/ReplaceDisallowCopyAndAssignMacroCheck.cpp

## Purpose
Implements `modernize-replace-disallow-copy-and-assign-macro`, replacing configured macro invocations with deleted copy constructor and assignment declarations.

## Important APIs/Data Structures
Defines `ReplaceDisallowCopyAndAssignMacroCallbacks`, a `PPCallbacks` subclass. Uses `MacroExpands`, `MacroArgs`, `Preprocessor`, `IdentifierInfo`, and `utils::lexer::findNextTokenSkippingComments`.

## Control Flow
The callback filters macro expansions by name and exactly one unexpanded argument. It requires a simple identifier argument for the class name. It formats two deleted declarations and appends a semicolon unless the next token already is one. The diagnostic replaces the macro expansion range.

## Dependencies
Depends on preprocessor APIs, macro argument handling, lexer utilities, and `llvm::formatv`.

## Integration Points
Registered as `modernize-replace-disallow-copy-and-assign-macro`. Option `MacroName` defaults to `DISALLOW_COPY_AND_ASSIGN`.

## Risks
Only simple non-preexpanded identifier arguments are supported. The replacement assumes the macro expands where declarations are valid and preserves access section semantics from the original location.

## Test/Build Signals
Tests should cover default and custom macro names, existing/missing semicolon, arguments needing preexpansion, non-identifier arguments, and expansion range replacement.
