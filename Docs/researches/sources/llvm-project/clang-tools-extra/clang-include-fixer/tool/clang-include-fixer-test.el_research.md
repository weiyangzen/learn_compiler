# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/tool/clang-include-fixer-test.el

## Purpose
This file contains ERT unit tests for the Emacs integration functions in `clang-include-fixer.el`.

## Important APIs and Data Structures
The tests use Emacs `ert`, temporary buffers, `c++-mode`, buffer strings, overlays, and functions `clang-include-fixer--insert-line`, `clang-include-fixer--symbol-at-point`, and `clang-include-fixer--highlight`.

## Control Flow
Each `ert-deftest` constructs a small buffer scenario, invokes an internal helper, and asserts the resulting buffer text, symbol string, or overlay bounds.

## Dependencies
It requires `clang-include-fixer`, `cc-mode`, and `ert`.

## Integration Points
These tests validate editor-side logic that avoids unnecessary full-buffer replacement, identifies qualified symbols, and highlights affected ranges from clang-include-fixer JSON.

## Risks
The tests cover helper behavior, not subprocess integration or JSON parsing. Byte offsets and buffer positions are sensitive to encoding; the highlight test sets `utf-8-unix`.

## Test/Build Signals
Running ERT for this file should pass the four defined tests. Additional coverage should exercise asynchronous process sentinels and header selection.
