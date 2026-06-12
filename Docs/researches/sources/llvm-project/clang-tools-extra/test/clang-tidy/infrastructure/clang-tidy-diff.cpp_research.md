# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/infrastructure/clang-tidy-diff.cpp

## Purpose
This is a clang-tidy infrastructure lit test. It validates driver or harness behavior for clang tidy diff, using clang-tidy command-line options and FileCheck expectations rather than a readability checker implementation.

## Important APIs/Data Structures
Important APIs are the `clang-tidy` executable, lit substitutions, FileCheck/count/not helpers, and any named check options in the `RUN:` lines. Local source constructs include A, B, f, g, placeholder_for_f.

Concrete entities observed in this file:
- Types/enums: A, B.
- Functions/declarations: f, g, placeholder_for_f.

## Control Flow
Lit executes 8 `RUN:` command(s). Those commands may set up temporary files, invoke clang-tidy with selected checks/options, and compare stdout/stderr or fix output using FileCheck prefixes J1, JMAX, NOT, QUIET-NOT, SANITY, QUIET, SANITY-NOT.

Key execution directives:
- `sed 's/placeholder_for_f/f/' %s > %t.cpp`
- `clang-tidy -checks=-*,modernize-use-override %t.cpp -- -std=c++11 | FileCheck -check-prefix=CHECK-SANITY %s`
- `not diff -U0 %s %t.cpp | %clang_tidy_diff -checks=-*,modernize-use-override -- -std=c++11 2>&1 | FileCheck %s --check-prefixes=CHECK,CHECK-JMAX`
- `not diff -U0 %s %t.cpp | %clang_tidy_diff -checks=-*,modernize-use-override -quiet -- -std=c++11 2>&1 | FileCheck -check-prefix=CHECK-QUIET %s`
- `mkdir -p %t.dir/compilation-database-test/`
- `echo '[{"directory": "%t.dir", "command": "clang++ -o test.o -std=c++11 %t.cpp", "file": "%t.cpp"}]' > %t.dir/compilation-database-test/compile_commands.json`
- `not diff -U0 %s %t.cpp | %clang_tidy_diff -checks=-*,modernize-use-override -path %t.dir/compilation-database-test 2>&1 | FileCheck -check-prefix=CHECK %s`
- `not diff -U0 %s %t.cpp | %clang_tidy_diff -checks=-*,modernize-use-override -j 1 -- -std=c++11 2>&1 | FileCheck %s --check-prefix=CHECK-J1`

## Dependencies
Depends on clang-tidy, lit shell features, FileCheck, and any helper inputs mentioned by the commands. Source-level dependencies are self-contained unless the RUN lines create or reference files; required features are none; unsupported targets are system-windows.

## Integration Points
Integrated in `clang-tools-extra/test/clang-tidy/infrastructure` as coverage for clang-tidy test harness behavior, command-line semantics, profile/config output, duplicate diagnostics/fixes, databases, filters, or custom-check plumbing. It helps protect the testing infrastructure that checker-specific tests rely on.

## Risks
Risks include brittle stdout text, platform-specific shell commands, temporary path assumptions, and diagnostic ordering. Tests with `not`, `count`, generated databases, or VFS/config fixtures can fail when tool output wording or lit substitutions change even if semantic behavior is intact.

## Test/Build Signals
Test/build signals: 30 line(s), 8 `RUN:` command(s), 12 FileCheck-style directive(s), 0 fix-it expectation marker(s), and 8 expected warning text occurrence(s). Required lit features: none. Unsupported environments: system-windows.

Representative source/config anchors:
- `// UNSUPPORTED: system-windows`
- `// CHECK-J1: Running clang-tidy in 1 threads...`
- `struct A {`
