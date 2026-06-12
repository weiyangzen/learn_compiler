# Research: sources/llvm-project/libc/test/src/math/smoke/ILogbTest.h

## Purpose
This header tests integer logb variants by checking special return constants, powers of two, representative finite integers, and sampled normal/subnormal bit ranges.

## Important APIs/Data Structures
LlvmLibcILogbTest<OutType, InType> uses FPBits<InType>, StorageType, IntLogbConstants<OutType>, fputil::frexp, and Func as OutType (*)(InType). LIST_INTLOGB_TESTS expands the reusable fixture into five TEST_F cases.

## Control Flow
The fixture verifies zero, NaN, and infinity against FP_LOGB0, FP_LOGBNAN, and T_MAX. It then checks exact exponents for powers and integers, followed by sampled StorageType walks over subnormal and normal ranges where frexp exponent must equal ilogb(x)+1.

## Dependencies
Dependencies include cpp::max, FPBits, ManipulationFunctions, FEnvSafeTest, and UnitTest.

## Integration Points
It integrates any typed ilogb-like libc entry point with shared range-sampling behavior while allowing output integer type variation.

## Risks
Sampling avoids exhaustive coverage and can miss isolated bit-pattern bugs. Boundary constants must match the output type, and storage arithmetic can be delicate for small or unusual formats.

## Test/Build Signals
Signals are correct special constants, exact expected exponents for finite examples, and sampled agreement with fputil::frexp across normal and subnormal inputs.
