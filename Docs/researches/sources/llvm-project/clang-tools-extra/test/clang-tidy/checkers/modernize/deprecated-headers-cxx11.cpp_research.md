# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/deprecated-headers-cxx11.cpp

## Purpose
This test verifies `modernize-deprecated-headers` in C++11-or-later mode, where additional C headers are deprecated and should be replaced with their `c...` C++ wrapper headers.

## Important APIs/Data Structures
- `%check_clang_tidy -std=c++11-or-later` drives the check.
- The tested header map includes C++03-era replacements plus C++11 additions: `fenv.h` to `cfenv`, `inttypes.h` to `cinttypes`, `stdint.h` to `cstdint`, `tgmath.h` to `ctgmath`, and `uchar.h` to `cuchar`.
- No-effect headers `stdalign.h`, `stdbool.h`, and `iso646.h` are expected to be removed/commented.

## Control Flow
The file first checks angle includes, then quoted includes, with `CHECK-MESSAGES` and `CHECK-FIXES` after each include. The control path is purely preprocessor-driven: include directives are observed and rewritten according to language standard and header classification.

## Dependencies
It uses `Inputs/deprecated-headers` as a system include path via `-extra-arg-before=-isystem...`. The test depends on clang-tidy's ability to emit fixes for include directives in both angle and quote form.

## Integration Points
This test ties the check to C++ standard detection, include spelling normalization, header lookup, and fix-it generation. It complements the C++03 file by proving the standard-specific header map expands in C++11-or-later mode.

## Risks
Regressions may omit C++11-added headers, rewrite includes with the wrong angle/quote form, or incorrectly warn on no-effect headers with replacement text instead of removal. Header map completeness is the main behavior under test.

## Test/Build Signals
The RUN line invokes `%check_clang_tidy -std=c++11-or-later` with the local deprecated-headers include path. Passing requires all expected replacements and no-effect header removals.
