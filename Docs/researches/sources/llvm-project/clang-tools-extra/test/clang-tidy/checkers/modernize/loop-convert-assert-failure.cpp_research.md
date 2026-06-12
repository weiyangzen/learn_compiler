# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/loop-convert-assert-failure.cpp

## Purpose
This negative crash-regression test ensures `modernize-loop-convert` does not assert or crash on malformed C++ input involving iterator-like syntax.

## Important APIs/Data Structures
- RUN uses `not clang-tidy %s -checks=-*,modernize-loop-convert --` because the source is intentionally invalid.
- `LinguisticItem` and nested `x1` provide incomplete, syntactically broken declarations and a malformed loop.
- There are no expected diagnostics beyond process behavior.

## Control Flow
clang-tidy is invoked on invalid code and is expected to fail normally rather than hit an internal assertion. The check must tolerate partial AST or parser recovery without assuming complete iterator expressions.

## Dependencies
The file has no includes. It depends on clang-tidy's crash behavior and lit's `not` command to invert expected nonzero exit status.

## Integration Points
This test integrates the loop-convert matcher with clang parser recovery and diagnostic paths on broken input.

## Risks
The regression risk is an unchecked assumption in loop-convert analysis that dereferences invalid AST nodes or expects complete begin/end expressions.

## Test/Build Signals
The single RUN line passes if clang-tidy exits with failure due to invalid code but does not assert. The comment explicitly states the expected signal: no clang-tidy assertion failure.
