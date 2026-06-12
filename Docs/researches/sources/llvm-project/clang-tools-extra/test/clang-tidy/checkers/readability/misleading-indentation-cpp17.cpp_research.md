# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/misleading-indentation-cpp17.cpp

## Purpose
C++17-specific coverage for `readability-misleading-indentation`, especially template or modern syntax forms that previously risked delayed parsing interactions.

## Important APIs/Data Structures
Uses ordinary control flow with C++17-or-later mode and `-fno-delayed-template-parsing`. The file's key data is indentation column alignment rather than runtime APIs.

## Control Flow
A small fixture creates an `if`/`else` indentation mismatch. The check must diagnose the misleading indentation at the expected source location.

## Dependencies
Requires C++17-or-later parsing and the clang-tidy test wrapper flag disabling delayed template parsing.

## Integration Points
Complements the main misleading-indentation test by pinning behavior under a newer language standard.

## Risks
Indentation checks are sensitive to token locations and parser modes. This file protects against C++17 syntax changing the detected association between `if` and `else`.

## Test/Build Signals
Passing requires the single expected warning under `%check_clang_tidy -std=c++17-or-later`.
