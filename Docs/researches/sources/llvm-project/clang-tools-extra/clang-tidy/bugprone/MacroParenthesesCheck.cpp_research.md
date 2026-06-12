# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/MacroParenthesesCheck.cpp

## Purpose
Implements a preprocessor-only check that warns when macro replacement lists or macro arguments containing operators are not protected by parentheses, which can change precedence at expansion sites.

## Important APIs/Data Structures
Defines `MacroParenthesesPPCallbacks` with helper predicates for surrounding tokens, keywords, warning operators, and possible variable declarations. It uses `MacroInfo`, `Token`, `Lexer::getSourceText`, and `FixItHint` insertions.

## Control Flow
`registerPPCallbacks` installs the callback. The callback examines macro definitions: `replacementList` evaluates the whole replacement and `argument` evaluates parameter occurrences inside the replacement list. It skips declarations, keywords, and selected operator-like macros, then emits diagnostics with insert-parentheses fix-its.

## Dependencies
Depends on the local header, `CompilerInstance`, `PPCallbacks`, and `Preprocessor`. It is driven by macro definition tokens rather than AST nodes.

## Integration Points
Integrated through clang-tidy's PP callback mechanism. It can diagnose command-line macro definitions specially by including macro text in the diagnostic.

## Risks
Token heuristics can produce both false positives and false negatives: not every operator expression needs parentheses, and some complex macro bodies are deliberately skipped. Fix-its depend on token locations and are sensitive to macros from non-file buffers.

## Test/Build Signals
Tests should cover replacement-list parentheses, argument parentheses, function-like and object-like macros, declaration-like macros, command-line macros, operators at boundaries, token pasting/stringizing, and fix-it insertion points. Build signals include PP callback and token API compatibility.
