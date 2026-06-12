# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/suspicious-semicolon.cpp

## Purpose
This core fixture tests `bugprone-suspicious-semicolon`, detecting likely accidental empty bodies after `if`, `while`, `for`, and related control statements.

## Important APIs/Data Structures
It uses small functions named `fail*` and `correct*` plus a declaration `bool g()` to create suspicious and accepted control-flow forms. The data structures are ordinary local variables and conditions.

## Control Flow
The file varies indentation, bracing, nested statements, loops, and intentionally empty bodies. Diagnostics are expected when a trailing semicolon makes the following statement look like the intended body.

## Dependencies
The RUN line invokes `%check_clang_tidy %s bugprone-suspicious-semicolon %t`.

## Integration Points
It validates token-source handling, indentation heuristics, control-statement AST matching, and no-warning cases for deliberate empty loops or correctly braced code.

## Risks
The check is formatting-sensitive, so changes to indentation or parser recovery can alter warnings. False positives in deliberate empty-body idioms are the main user-facing risk.

## Test/Build Signals
Passing means accidental-looking empty bodies are reported and documented correct patterns stay silent.
