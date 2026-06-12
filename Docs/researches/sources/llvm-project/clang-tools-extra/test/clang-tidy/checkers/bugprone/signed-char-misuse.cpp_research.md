# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/signed-char-misuse.cpp

## Purpose
This is the main C++ test for `bugprone-signed-char-misuse`, covering direct conversions, casts, comparisons, array subscripts, and accepted safe patterns.

## Important APIs and Data Structures
Important constructs include `signed char`, `unsigned char`, explicit casts to integer types, pointer dereferences, signed/unsigned char comparisons, non-ASCII constants, C arrays, a minimal `std::array`, and safe casts through `unsigned char`.

## Control Flow
The positive section warns on signed-char widening, explicit casts, comparisons with unsigned char in risky cases, and array subscripts that cast signed char to unsigned integer. The ignored section covers unsigned char, positive constants, nested expressions, bool conversions, char-to-char conversions, casted comparisons, ASCII constants, and properly cast subscripts.

## Dependencies
It depends on C++ type conversion rules and the local minimal `std::array` template.

## Integration Points
It integrates the checker with implicit casts, explicit casts, comparisons, and subscript expressions.

## Risks
Risks include noisy warnings for ASCII-safe code or missed warnings where explicit casts hide the signed-char source.

## Test/Build Signals
Signals are expected warnings in the caught section and no warnings in the ignored section.
