# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/incorrect-enable-shared-from-this.cpp

## Purpose
This C++ clang-tidy regression test validates `bugprone-incorrect-enable-shared-from-this`, which requires public inheritance from `std::enable_shared_from_this` or from a base that provides it. 

## Important APIs/Data Structures
The important surface is class and struct inheritance defaults, explicit access specifiers, multiple inheritance, aliases, template aliases, nested bases, dependent bases, and fix-it access insertion.  The local fixtures define types such as `enable_shared_from_this`, `BadClassExample`, `BadClass2Example`, `BadStructExample`, `GoodClassExample`; macros such as `PRIVATE_ESFT_CLASS`, `DEFAULT_ESFT_CLASS`, `PUBLIC_ESFT_CLASS`, `PRIVATE_ESFT_STRUCT`, `DEFAULT_ESFT_STRUCT`. The comments with `CHECK-MESSAGES`, `CHECK-NOTES`, `CHECK-FIXES`, and related suffixes are part of the test contract because they define exactly which diagnostics, notes, and rewrites the checker must produce.

## Control Flow
The file defines many good and bad inheritance forms. Diagnostics target private/default inheritance and some indirect base cases, while fix checks show insertion of `public` in the correct base-specifier position. For this specific file, `incorrect-enable-shared-from-this.cpp` contains 180 source lines and is organized as a sequence of small fixtures rather than as one executable program.  Representative expected warning text includes: ``BadClassExample` is not publicly inheriting from `std::enable_shared_from_this`, which will cause unintended behaviour when using `shared_from_this`; make the inheritance public`; ``BadClass2Example` is not publicly inheriting from `std::enable_shared_from_this`, which will cause unintended behaviour when using `shared_from_this`; make the inheritance public`; ``BadStructExample` is not publicly inheriting from `std::enable_shared_from_this`, which will cause unintended behaviour when using `shared_from_this`; make the inheritance public`; ``BadMultiClassExample` is not publicly inheriting from `std::enable_shared_from_this`, which will cause unintended behaviour when using `shared_from_this`; make the inheritance public`.

## Dependencies
 The file is mostly self-contained and uses local declarations or minimal built-in language constructs. The external dependency is the LLVM lit `%check_clang_tidy` helper plus FileCheck-style comments embedded in the source. It is driven by `1` `RUN:` directive(s) using `%check_clang_tidy`. Standards exercised: `c++11-or-later`.

## Integration Points
The file integrates with the clang-tools-extra test suite through its `RUN:` lines and with the named checker `incorrect-enable-shared-from-this` through expected diagnostics in comments. It also integrates with Clang parsing and semantic analysis for the selected language mode, target flags, and checker configuration, so this test is useful when changing either the checker implementation or the frontend behavior that supplies AST nodes and type information.

## Risks
Access defaults differ between `class` and `struct`, and aliases or indirect bases can hide the underlying `enable_shared_from_this`. Incorrect fix-its can alter unrelated base access or fail with multiple bases. In this file, the encoded risk surface is visible in 25 diagnostic-check lines, 0 note-check lines, 17 fix-it-check lines, and 0 negative-check lines. Those counts matter because removing or broadening a matcher can silently change positive and negative coverage in different ways.

## Test/Build Signals
A passing signal is that `%check_clang_tidy` emits exactly the expected diagnostics and fix-it output for `sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/incorrect-enable-shared-from-this.cpp` under the configured standard, target, and options. A failing signal would be missing warnings, extra warnings on negative cases, changed wording or source locations in `CHECK` comments, or changed fix-it text where `CHECK-FIXES` is present. This report is based only on the listed source file and its embedded test directives.
