# Research: sources/llvm-project/clang-tools-extra/include-cleaner/test/CMakeLists.txt

## Purpose
Configures include-cleaner lit regression and unit-test suites.

## Important APIs/data structures
Uses `CLANG_INCLUDE_CLEANER_TEST_DEPS`, `configure_lit_site_cfg`, `add_lit_testsuite`, and optional target detection for `FileCheck`, `not`, and `count`.

## Control flow
Builds the dependency list, configures main and unit lit site configs, and creates `check-clang-include-cleaner` over the binary test directory.

## Dependencies
Depends on `ClangIncludeCleanerTests`, `clang-include-cleaner`, lit config templates, and LLVM test tools.

## Integration points
Hooks include-cleaner tests into LLVM's lit testing infrastructure.

## Risks
Missing optional test-tool targets can reduce available test features. Misconfigured source/binary paths will make lit unable to find tests.

## Test/build signals
Successful `check-clang-include-cleaner` target configuration and execution validate this file.
