# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/easily-swappable-parameters-relatedness.c

## Purpose
This C test verifies `SuppressParametersUsedTogether: 1` for `bugprone-easily-swappable-parameters`, including pre-C23 K&R function edge cases.

## Important APIs/Data Structures
It declares `add`, defines `notRelated`, `addedTogether`, and conditionally declares old-style `myprint` plus `passedToSameKNRFunction`.

## Control Flow
The file contrasts unrelated adjacent parameters with parameters passed together to the same function. The K&R case documents a known false positive before C23.

## Dependencies
It uses `%check_clang_tidy` in C99/C11/C17 and C23-or-later modes with `-Wno-strict-prototypes`.

## Integration Points
It checks same-use suppression in C, standard-version-sensitive old-style declarations, and check suffix behavior for expected diagnostics before C23.

## Risks
The known false positive around K&R-style declarations is documented in comments. Fixing it would require changing the RUN structure and expected suffixes.

## Test/Build Signals
Two `RUN` lines use different C standards. `notRelated` always warns; `passedToSameKNRFunction` warns only under `CHECK-MESSAGES-BEFORE-C23`.
