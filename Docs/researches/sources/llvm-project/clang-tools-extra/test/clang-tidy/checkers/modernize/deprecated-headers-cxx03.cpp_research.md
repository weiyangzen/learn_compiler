# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/deprecated-headers-cxx03.cpp

## Purpose
This test verifies `modernize-deprecated-headers` in C++98 mode. It checks replacement of traditional C headers with C++ wrapper headers and removal of C headers that have no effect in C++.

## Important APIs/Data Structures
- `%check_clang_tidy -std=c++98` runs the check with `-isystem%S/Inputs/deprecated-headers`.
- Angle and quoted includes are both tested for headers such as `assert.h`, `stdio.h`, `wchar.h`, and `wctype.h`.
- `stdalign.h`, `stdbool.h`, and `iso646.h` are expected to be removed/commented rather than replaced.

## Control Flow
The file lists deprecated C headers first as angle includes and then as quoted includes. It also includes C++11-deprecated headers such as `fenv.h`, `stdint.h`, and `uchar.h` with comments indicating no diagnostics in C++03.

## Dependencies
The test uses the local `Inputs/deprecated-headers` directory as a system include path so quoted header names resolve in a controlled way. It depends on clang-tidy include rewriting and FileCheck fix validation.

## Integration Points
This test integrates the check with preprocessor include callbacks, standard-version-specific header maps, quoted versus angled include spelling, and no-effect header removal.

## Risks
The key risk is applying C++11 header deprecation rules too early in C++03. Other risks include mishandling quoted includes, replacing no-effect headers instead of removing them, or losing trailing comments.

## Test/Build Signals
The RUN line is `%check_clang_tidy -std=c++98 %s modernize-deprecated-headers %t -- -extra-arg-before=-isystem%S/Inputs/deprecated-headers`. Passing requires expected warnings and fix-its for pre-C++11 deprecated headers only.
