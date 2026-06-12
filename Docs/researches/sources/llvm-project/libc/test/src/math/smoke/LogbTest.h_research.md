# Research: sources/llvm-project/libc/test/src/math/smoke/LogbTest.h

## Purpose
This header tests logb-family functions returning the unbiased exponent as a floating value.

## Important APIs/Data Structures
LogbTest<T> is an FEnvSafeTest fixture with LogbFunc as T (*)(T). It relies on DECLARE_SPECIAL_CONSTANTS, FPBits, StorageType, STORAGE_MAX, HIDDEN_BIT, and fputil::frexp.

## Control Flow
The tests cover NaN, infinities, and zeros; exact powers of two; representative integers; and a sampled walk over the full storage range that compares logb(x)+1 to frexp exponent.

## Dependencies
Dependencies are cpp::max, ManipulationFunctions, FEnvSafeTest, FPMatcher, and UnitTest.

## Integration Points
LIST_LOGB_TESTS exposes the shared fixture to logb/logbf/logbl smoke tests.

## Risks
Range coverage is sampled rather than exhaustive and depends on raw storage ordering. The header lacks its own include guard in the observed file, so repeated inclusion would rely on build structure.

## Test/Build Signals
Signals are NaN/infinity/negative-infinity special outputs, exact exponent values for finite examples, and sampled agreement with frexp over nonzero finite bit patterns.
