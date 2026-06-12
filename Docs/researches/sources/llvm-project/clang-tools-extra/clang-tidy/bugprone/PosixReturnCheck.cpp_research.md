# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/PosixReturnCheck.cpp

## Purpose
Implements detection of invalid comparisons against POSIX functions that return either zero/nonzero status or non-negative values, such as comparing unsigned-like return domains against impossible negative or positive values.

## Important APIs/Data Structures
Uses `getFunctionSpelling` to extract the callee spelling for diagnostics. Matcher bindings include `call`, `binop`, `ltzop`, and `atop` for different always-true/false comparison forms.

## Control Flow
`registerMatchers` adds matchers for POSIX return-value comparisons, including functions that only return non-negative values and comparisons that are always true or false. `check` selects the bound comparison case, emits the relevant diagnostic, and sometimes suggests a replacement operator.

## Dependencies
Depends on `ASTContext`, `ASTMatchFinder`, `ASTMatchers`, and `Lexer`. It uses function name matchers, binary operator comparisons, integer literals, and token-source extraction.

## Integration Points
Integrated as an AST check for C/POSIX API idioms. It emits fix-its for comparison operators where the intended check can be made meaningful.

## Risks
The check relies on a curated function-name set and return-domain assumptions; platform-specific wrappers or functions with similar names are outside scope. Fix-it suggestions for comparisons can still require user review of intent.

## Test/Build Signals
Tests should cover each matched POSIX function category, impossible `< 0`/`> 0`/`== -1` style comparisons, `posix_openpt` exclusion, operator fix-its, namespaces, and macro expressions. Build signals include matcher and lexer source-text APIs.
