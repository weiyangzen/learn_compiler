# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/branch-clone-2.cpp

## Purpose
Large regression suite for `bugprone-branch-clone`, covering identical conditional arms, switch branches, and repeated branch bodies.

## Important APIs/Data Structures
Uses helper functions, pointer arithmetic, conditional operators, if/else chains, loops with break/continue, casts, function calls, switch labels, nested conditions, and no-warning comparison cases. Representative declarations: `int func(void)`; `int func2(void)`; `int funcParam(int a)`; `int checkNotEqualIntPointerLiteralCompare1(void) {`; `int* p = 0;`.

## Control Flow
The file first checks expression-equivalence boundaries, especially cases that must not warn. It then tests identical true/false conditional operands, identical if/else bodies, repeated else-if branches, switch case clone ranges, and edge cases involving side effects or different semantics. The source has 768 lines, 90 CHECK directives, and 41 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained `%check_clang_tidy` test. RUN lines: `RUN: %check_clang_tidy %s bugprone-branch-clone %t --`

## Integration Points
This is a broad behavioral baseline for the branch-clone checker and its notes identifying where cloned branches end or begin. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Semantic equivalence is intentionally conservative. Over-normalizing expressions can report false positives on commutative-looking but side-effecting code, while under-normalizing misses real clones.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Diagnostic behavior is asserted by 90 total CHECK lines.
