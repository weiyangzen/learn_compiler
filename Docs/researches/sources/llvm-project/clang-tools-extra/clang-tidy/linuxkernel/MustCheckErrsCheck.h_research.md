# Research: sources/llvm-project/clang-tools-extra/clang-tidy/linuxkernel/MustCheckErrsCheck.h

## Purpose
Declares the Linux kernel clang-tidy check that enforces use of Linux error helper return values.

## Important APIs/Data Structures
`MustCheckErrsCheck` derives from `ClangTidyCheck`, provides the standard constructor, and overrides `registerMatchers` and `check`.

## Control Flow
The header establishes a matcher-based check: source files instantiate the class, register AST matchers for error helpers and wrapper calls, then process matches with diagnostics.

## Dependencies
Depends on `../ClangTidyCheck.h` for base class and AST matcher signatures.

## Integration Points
Included by the Linux kernel module registration file and the implementation file. Its namespace `clang::tidy::linuxkernel` matches the check name prefix.

## Risks
No language gate is declared, so the check can run wherever the underlying AST constructs are available; changing that would affect kernel C coverage.

## Test/Build Signals
Compiled through the Linux kernel clang-tidy module. Functional tests should verify that the header's check type is registered under `linuxkernel-must-check-errs`.
