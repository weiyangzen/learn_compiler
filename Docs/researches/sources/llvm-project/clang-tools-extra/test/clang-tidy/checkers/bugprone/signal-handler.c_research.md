# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/signal-handler.c

## Purpose
This C test is the main C-language coverage for `bugprone-signal-handler`, including direct handlers, transitive calls, external functions, recursion, and C standard-version differences.

## Important APIs and Data Structures
Important APIs are `signal`, `printf`, `abort`, `_Exit`, `SIG_IGN`, `SIG_DFL`, external `f_extern`, external handler `f_extern_handler`, and a system-header `other_call` fixture. It defines handler functions and helper call chains.

## Control Flow
The test registers handlers with `signal` and checks diagnostics at unsafe calls plus notes showing call paths and registration sites. It covers direct unsafe standard calls, unknown external calls, safe helper calls, transitive bad calls, multiple calls, recursion, constant-false branches, function pointers not evaluated by the check, and `other_call` behavior before C23.

## Dependencies
It depends on C99/C11/C17 and C23-or-later RUN lines, local system headers, and call graph traversal in the checker.

## Integration Points
It integrates diagnostics, notes, registration detection, C standard gating, and conservative treatment of external functions.

## Risks
Risks include path explosion or duplicate diagnostics in recursive/multiple-call cases, and version-specific false positives around C23 signal-handler allowances.

## Test/Build Signals
Signals are `CHECK-NOTES` and `CHECK-NOTES-BEFORE-23` diagnostics with notes tying unsafe calls back to the registered signal handler.
