# Research: sources/llvm-project/libc/test/src/math/smoke/HypotTest.h

## Purpose
This header supplies smoke coverage for hypot-family functions, focusing on special NaN/infinity rules and exact Pythagorean triples.

## Important APIs/Data Structures
HypotTestTemplate<T> derives from testing::Test and defines Func as T (*)(T, T). It uses DECLARE_SPECIAL_CONSTANTS and a small constexpr table of triples such as 3-4-5 and 7-24-25.

## Control Flow
test_special_numbers first checks NaN/infinity precedence, with sNaN cases disabled on NVPTX, then runs each triple through both argument orders and all sign combinations under all rounding modes.

## Dependencies
Dependencies are FPMatcher, UnitTest, architecture property macros, and the libc test special constants.

## Integration Points
Concrete hypot, hypotf, or related tests include the header and instantiate the template with the implementation function pointer.

## Risks
The NVPTX exclusion documents a target-specific sNaN behavior risk. The exact triple checks are narrow smoke tests and do not exercise overflow-avoidance scaling or general accuracy.

## Test/Build Signals
Signals are all-rounding equality for exact triples, infinity dominance over quiet NaNs when one argument is infinite, and NaN propagation for pure NaN cases.
