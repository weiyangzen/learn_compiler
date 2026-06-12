# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/loop-convert-negative.cpp

## Purpose
This negative test ensures `modernize-loop-convert` does not warn or rewrite loops that are unsafe or unsupported for range-for conversion.

## Important APIs/Data Structures
- RUN invokes `%check_clang_tidy %s modernize-loop-convert %t -- -- -I %S/Inputs/loop-convert`.
- Top-level `CHECK-FIXES-NOT` rejects any generated range-for pattern, and `CHECK-MESSAGES-NOT` rejects modernize-loop-convert diagnostics.
- Namespaces include `Negative`, `NegativeIterator`, `NegativePseudoArray`, `NegativeMultiEndCall`, and `NoUsages`.

## Control Flow
The file enumerates bad loop shapes: nonzero or mismatched bounds, unusual increments, independent index use, multiple arrays, bad begin/end calls, iterator misuse, different containers, non-ADL calls, multiple end calls, and loops with no element usages. Every scenario should remain unchanged.

## Dependencies
It depends on the local `Inputs/loop-convert` fixture types. The primary test mechanism is absence of diagnostics and absence of rewritten range-for syntax.

## Integration Points
This integrates the check's safety filters with loop-shape recognition, array and pseudo-array analysis, iterator validity, ADL/std begin-end constraints, and data-flow-like usage checks.

## Risks
The main risk is false positives: an apparently simple loop may use the index or iterator in a way range-for cannot preserve. This file is the guardrail against over-eager modernization.

## Test/Build Signals
Passing means no `modernize-loop-convert` messages and no range-for fix patterns appear in the rewritten output.
