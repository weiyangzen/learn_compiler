# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/infrastructure/custom-query-check-not-enable.cpp

## Purpose
This is a clang-tidy infrastructure lit test. It validates driver or harness behavior for custom query check not enable, using clang-tidy command-line options and FileCheck expectations rather than a readability checker implementation.

## Important APIs/Data Structures
Important APIs are the `clang-tidy` executable, lit substitutions, FileCheck/count/not helpers, and any named check options in the `RUN:` lines. Local source constructs include f.

Concrete entities observed in this file:
- Functions/declarations: f.
- Top-level/local notable variables: V.

## Control Flow
Lit executes 3 `RUN:` command(s). Those commands may set up temporary files, invoke clang-tidy with selected checks/options, and compare stdout/stderr or fix output using FileCheck prefixes SUB-DIR-APPEND, EMPTY.

Key execution directives:
- `sed -e "s:INPUT_DIR:%S/Inputs/custom-query-check:g" -e "s:OUT_DIR:%t:g" -e "s:MAIN_FILE:%s:g" %S/Inputs/custom-query-check/vfsoverlay.yaml > %t.yaml`
- `clang-tidy --allow-no-checks %t/cqc-main.cpp -checks='-*,custom-*' -vfsoverlay %t.yaml -- | count 0`
- `clang-tidy --allow-no-checks %t/cqc-main.cpp -checks='-*,custom-*' -vfsoverlay %t.yaml --list-checks | FileCheck %s --check-prefix=LIST-CHECK`

## Dependencies
Depends on clang-tidy, lit shell features, FileCheck, and any helper inputs mentioned by the commands. Source-level dependencies are self-contained unless the RUN lines create or reference files; required features are none; unsupported targets are system-windows.

## Integration Points
Integrated in `clang-tools-extra/test/clang-tidy/infrastructure` as coverage for clang-tidy test harness behavior, command-line semantics, profile/config output, duplicate diagnostics/fixes, databases, filters, or custom-check plumbing. It helps protect the testing infrastructure that checker-specific tests rely on.

## Risks
Risks include brittle stdout text, platform-specific shell commands, temporary path assumptions, and diagnostic ordering. Tests with `not`, `count`, generated databases, or VFS/config fixtures can fail when tool output wording or lit substitutions change even if semantic behavior is intact.

## Test/Build Signals
Test/build signals: 14 line(s), 3 `RUN:` command(s), 3 FileCheck-style directive(s), 0 fix-it expectation marker(s), and 1 expected warning text occurrence(s). Required lit features: none. Unsupported environments: system-windows.

Representative source/config anchors:
- `// sed command does not work as-is on Windows.`
- `// UNSUPPORTED: system-windows`
- `long V;`
