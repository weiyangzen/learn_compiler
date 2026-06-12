# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/copy-constructor-init.cpp

## Purpose
This file tests `bugprone-copy-constructor-init`, which warns when a copy constructor fails to copy-construct eligible base classes.

## Important APIs/Data Structures
Fixture classes include copyable, non-copyable, empty, templated, alias-based, and private-base variants. Derived classes `X` through `X19` model missing base initializers, default construction of bases, multiple bases, template bases, macro-defined classes, aliases, and private inheritance.

## Control Flow
There is no runtime flow. Each class declaration is a copy-constructor shape, with `CHECK-MESSAGES` and `CHECK-FIXES` verifying warning and fix-it behavior.

## Dependencies
The source depends only on `%check_clang_tidy`.

## Integration Points
It exercises constructor initializer analysis, base-class copyability checks, template specialization naming, typedef/alias handling, macro source ranges, and fix-it generation.

## Risks
Fix-it output is sensitive to formatting and access to constructor parameter names. The checker must avoid non-copyable bases while still warning for private copyable bases.

## Test/Build Signals
The `RUN` line invokes `%check_clang_tidy %s bugprone-copy-constructor-init %t`; passing requires both diagnostics and rewritten constructor initializer lists to match.
