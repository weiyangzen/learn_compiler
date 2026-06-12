# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/loop-convert-const.cpp

## Purpose
This test verifies const-correct range variable inference in `modernize-loop-convert`. It checks when converted loops should use values, references, `const` references, or mutable references.

## Important APIs/Data Structures
- Fixture types `Str` and `ModifiesRightSide` model member functions, overloaded operators, and side effects.
- Helper functions `copyArg`, `nonConstRefArg`, and `constRefArg` test parameter-passing effects.
- Arrays and a local `vector` fixture exercise primitive and container element cases.
- `TestInsideConstFunction` checks member function constness.

## Control Flow
The source tests member calls and operators, passing elements to different function parameter categories, primitive element handling, taking references, containers of const elements, and loops inside const member functions. The check must inspect element use to choose safe range variable qualifiers.

## Dependencies
The test uses `%check_clang_tidy %s modernize-loop-convert %t` without external headers. All needed fixture types are local.

## Integration Points
This integrates loop-convert with const analysis, reference binding rules, operator/member-call mutability, and container element type deduction.

## Risks
Wrong qualifier inference can silently change behavior: copying where mutation is needed, mutating through a const reference, or adding const where a non-const reference parameter is used. Primitive-type cases also risk needless references.

## Test/Build Signals
Passing requires the expected `CHECK-MESSAGES` and `CHECK-FIXES` for each converted loop, especially where only the range variable qualifier differs.
