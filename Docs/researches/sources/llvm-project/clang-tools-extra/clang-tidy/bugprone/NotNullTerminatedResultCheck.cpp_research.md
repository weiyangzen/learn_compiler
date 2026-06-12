# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/NotNullTerminatedResultCheck.cpp

## Purpose
Implements a large check for memory and string handling calls whose result may not be null-terminated, including `memcpy`, `memmove`, `memchr`, `strncmp`, `strxfrm`, `strerror_s`, and wide-character variants.

## Important APIs/Data Structures
Important data includes bound-name constants such as `FunctionExpr`, `DestExpr`, `SrcExpr`, `LengthExpr`, and `WrongLength`; `LengthHandleKind`; destination/source/length helper functions; source-to-string helpers; and fix helpers for length adjustment, destination casts, capacity edits, function renaming, argument removal/insertion, and null-terminator insertion. Option `WantToUseSafeFunctions` and runtime `UseSafeFunctions` control `_s` suggestions.

## Control Flow
`registerPPCallbacks` stores the preprocessor pointer for macro inspection. `registerMatchers` builds reusable matchers for wrong length expressions (`strlen`, `wcslen`, `size`, `length`, `sizeof`), destination capacities from arrays/malloc/new, source expressions, null-terminator writes, and call contexts for each target function. `check` skips macro calls, detects Annex K availability macros, dispatches by callee name, and each fix method emits the relevant diagnostic and fix-its.

## Dependencies
Depends on `ASTContext`, `ASTMatchFinder`, `CompilerInstance`, `Lexer`, `PPCallbacks`, `Preprocessor`, and `<optional>`. It uses AST matching, source text extraction, macro tables, and fix-it construction extensively.

## Integration Points
Integrated as both an AST and preprocessor-aware clang-tidy check. It stores options, reads `__STDC_LIB_EXT1__` and `__STDC_WANT_LIB_EXT1__`, and produces complex source rewrites for C/C++ string and memory APIs.

## Risks
This file has high fix-it risk because it rewrites function names, arguments, casts, capacities, and sometimes inserts statements. It relies on source text, macro detection, simple length/capacity evaluation, and heuristics for string data/length relationships; macro calls are skipped to reduce unsafe edits.

## Test/Build Signals
Tests should cover every supported function family, known and unknown destination capacities, string literals, variables, `std::string::data/size`, malloc/new arrays, safe-function availability macros, wide-character variants, memchr-to-strchr rewrites, length increment/decrement, macros, and fix-it formatting. Build signals include matcher complexity, PP callback availability, and fix-it range stability.
