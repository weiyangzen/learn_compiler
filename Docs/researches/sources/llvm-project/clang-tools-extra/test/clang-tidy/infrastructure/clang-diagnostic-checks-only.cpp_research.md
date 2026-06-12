# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/infrastructure/clang-diagnostic-checks-only.cpp

## Purpose
This is a clang-tidy infrastructure lit test. It validates driver or harness behavior for clang diagnostic checks only, using clang-tidy command-line options and FileCheck expectations rather than a readability checker implementation.

## Important APIs/Data Structures
Important APIs are the `clang-tidy` executable, lit substitutions, FileCheck/count/not helpers, and any named check options in the `RUN:` lines. Local source constructs include f.

Concrete entities observed in this file:
- Functions/declarations: f.
- Top-level/local notable variables: i.

## Control Flow
Lit executes 1 `RUN:` command(s). Those commands may set up temporary files, invoke clang-tidy with selected checks/options, and compare stdout/stderr or fix output using FileCheck prefixes embedded in comments or command pipelines.

Key execution directives:
- `clang-tidy %s -checks='-*,clang-diagnostic-literal-conversion' --allow-no-checks -- -Wliteral-conversion | FileCheck %s`

## Dependencies
Depends on clang-tidy, lit shell features, FileCheck, and any helper inputs mentioned by the commands. Source-level dependencies are self-contained unless the RUN lines create or reference files; required features are none; unsupported targets are none.

## Integration Points
Integrated in `clang-tools-extra/test/clang-tidy/infrastructure` as coverage for clang-tidy test harness behavior, command-line semantics, profile/config output, duplicate diagnostics/fixes, databases, filters, or custom-check plumbing. It helps protect the testing infrastructure that checker-specific tests rely on.

## Risks
Risks include brittle stdout text, platform-specific shell commands, temporary path assumptions, and diagnostic ordering. Tests with `not`, `count`, generated databases, or VFS/config fixtures can fail when tool output wording or lit substitutions change even if semantic behavior is intact.

## Test/Build Signals
Test/build signals: 6 line(s), 1 `RUN:` command(s), 1 FileCheck-style directive(s), 0 fix-it expectation marker(s), and 1 expected warning text occurrence(s). Required lit features: none. Unsupported environments: none.

Representative source/config anchors:
- `void f() {`
- `int i = 1.5;`
- `// CHECK: :[[@LINE-1]]:11: warning: implicit conversion from 'double' to 'int' changes value from 1.5 to 1 [clang-diagnostic-literal-conversion]`
