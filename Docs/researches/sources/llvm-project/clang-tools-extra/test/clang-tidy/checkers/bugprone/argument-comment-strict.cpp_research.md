# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/argument-comment-strict.cpp

## Purpose
Tests strict-mode argument-comment matching.

## Important APIs/Data Structures
Uses a small set of calls whose comments vary by spelling, case, or similarity from parameter names. Representative declarations: `void f(int _with_underscores_);`; `void g(int x_);`; `void ignores_underscores() {`.

## Control Flow
With strict options enabled, the file expects diagnostics where the default checker might tolerate near matches. The source has 24 lines, 12 CHECK directives, and 4 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Runs `%check_clang_tidy` with strict check configuration. RUN lines: `RUN: %check_clang_tidy %s bugprone-argument-comment %t -- \` | `RUN:   -config="{CheckOptions: {bugprone-argument-comment.StrictMode: true}}" --`

## Integration Points
Captures the stricter policy surface for teams that want exact argument comment spelling. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Strict matching raises false-positive risk for accepted abbreviations or legacy comment conventions.

## Test/Build Signals
Build/test signal is the lit RUN command count (2) for clang-tidy. Fix-it behavior is asserted by 4 `CHECK-FIXES` lines. Diagnostic behavior is asserted by 12 total CHECK lines.
