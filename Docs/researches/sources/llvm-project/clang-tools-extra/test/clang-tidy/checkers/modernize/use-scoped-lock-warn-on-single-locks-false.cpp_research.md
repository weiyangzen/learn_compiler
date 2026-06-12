# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-scoped-lock-warn-on-single-locks-false.cpp

## Purpose
This test verifies `modernize-use-scoped-lock` when warnings for single `std::lock_guard` declarations are disabled.

## Important APIs/Data Structures
The file uses `<mutex>` and multiple lock-guard declarations, distinguishing isolated single locks from groups that can become one `std::scoped_lock`.

## Control Flow
The check is configured with `WarnOnSingleLocks: false`. Single-lock cases should not warn, while multiple related lock guards still produce diagnostics and notes.

## Dependencies
It depends on `<mutex>`, C++17 scoped lock availability, lexical scope analysis, and check option parsing.

## Integration Points
The test validates grouping logic independently from the single-lock modernization path.

## Risks
The check could suppress all diagnostics when single-lock warnings are disabled, or continue warning on single locks despite configuration.

## Test/Build Signals
Passing requires diagnostics only for multi-lock opportunities and no single-lock warnings.
