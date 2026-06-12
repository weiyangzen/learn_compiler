# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/branch-clone-fallthrough.cpp

## Purpose
Tests branch-clone handling of switch fallthrough attributes.

## Important APIs/Data Structures
Uses C++17 `[[fallthrough]]`, switch statements, case labels, default labels, braces around case bodies, and a `handle` helper. Representative declarations: `void handle(int);`; `void testSwitchFallthroughAttribute(int value) {`; `void testSwitchFallthroughAttributeAndBraces(int value) {`; `void testSwitchWithFallthroughAttributeAndCode(int value) {`; `void testSwitchWithFallthroughAndCode(int value) {`.

## Control Flow
Cases with explicit fallthrough attributes and no real duplicated code should pass. A switch with two consecutive case bodies containing the same statement and no attribute emits a warning and note. The source has 65 lines, 2 CHECK directives, and 1 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Runs `%check_clang_tidy` in C++17-or-later mode. RUN lines: `RUN: %check_clang_tidy -std=c++17-or-later %s bugprone-branch-clone %t --`

## Integration Points
Guards switch-branch clone detection against false positives caused by intentional fallthrough annotations. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Ignoring fallthrough-only branches is necessary, but code plus fallthrough still needs analysis. Braced cases alter statement boundaries.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Diagnostic behavior is asserted by 2 total CHECK lines.
