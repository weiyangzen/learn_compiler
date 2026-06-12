# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/signed-bitwise-standard-types.cpp

## Purpose
This C++ test validates `bugprone-signed-bitwise` behavior for standard-library flag-like enum types modeled by a local system header.

## Important APIs and Data Structures
Important data comes from `signed-bitwise-standard-types.h`, which defines `std::locale::category`, `std::ctype_base::mask`, and `std::ios_base` enum types. The test applies binary and unary bitwise operators to those values.

## Control Flow
The test includes the system-header fixture and then exercises enum values in assignments and operations. Some standard-like flag enums should still be diagnosed because their underlying type is signed in this fixture.

## Dependencies
It depends on the companion header and on system-header handling for checks in included declarations and use sites.

## Integration Points
It integrates signed-bitwise checking with standard-like enum flag types and implementation-dependent signedness.

## Risks
Risks include suppressing all standard flag enums as a special case or warning inconsistently between declarations and uses.

## Test/Build Signals
Signals are expected warnings for signed standard-type operands and accepted cases where operands are unsigned or otherwise not targeted.
