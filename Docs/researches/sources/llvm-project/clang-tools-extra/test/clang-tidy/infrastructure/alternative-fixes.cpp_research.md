# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/infrastructure/alternative-fixes.cpp

## Purpose
This is a clang-tidy infrastructure lit test. It validates driver or harness behavior for alternative fixes, using clang-tidy command-line options and FileCheck expectations rather than a readability checker implementation.

## Important APIs/Data Structures
Important APIs are the `clang-tidy` executable, lit substitutions, FileCheck/count/not helpers, and any named check options in the `RUN:` lines. Local source constructs include foo.

Concrete entities observed in this file:
- Functions/declarations: foo.

## Control Flow
Lit executes 1 `RUN:` command(s). Those commands may set up temporary files, invoke clang-tidy with selected checks/options, and compare stdout/stderr or fix output using FileCheck prefixes NOTES, FIXES.

Key execution directives:
- `%check_clang_tidy %s "llvm-namespace-comment,clang-diagnostic-*" %t -- --fix-notes`

## Dependencies
Depends on clang-tidy, lit shell features, FileCheck, and any helper inputs mentioned by the commands. Source-level dependencies are self-contained unless the RUN lines create or reference files; required features are none; unsupported targets are none.

## Integration Points
Integrated in `clang-tools-extra/test/clang-tidy/infrastructure` as coverage for clang-tidy test harness behavior, command-line semantics, profile/config output, duplicate diagnostics/fixes, databases, filters, or custom-check plumbing. It helps protect the testing infrastructure that checker-specific tests rely on.

## Risks
Risks include brittle stdout text, platform-specific shell commands, temporary path assumptions, and diagnostic ordering. Tests with `not`, `count`, generated databases, or VFS/config fixtures can fail when tool output wording or lit substitutions change even if semantic behavior is intact.

## Test/Build Signals
Test/build signals: 10 line(s), 1 `RUN:` command(s), 4 FileCheck-style directive(s), 1 fix-it expectation marker(s), and 1 expected warning text occurrence(s). Required lit features: none. Unsupported environments: none.

Representative source/config anchors:
- `void foo(int a) {`
- `if (a = 1) {`
- `// CHECK-NOTES: [[@LINE-1]]:9: warning: using the result of an assignment as a condition without parentheses [clang-diagnostic-parentheses]`
