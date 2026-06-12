# Research: sources/llvm-project/libc/test/src/math/smoke/CopySignTest.h

## Purpose
This header defines reusable smoke tests for `copysign` variants, verifying sign transfer without changing magnitude.

## Important APIs/Data Structures
- `CopySignTest<T>` derives from `FEnvSafeTest`.
- `CopySignFunc` is `T (*)(T, T)`.
- `FPBits<T>` and `StorageType` come from `DECLARE_SPECIAL_CONSTANTS`.
- `LIST_COPYSIGN_TESTS` generates special-value and range tests.

## Control Flow
`testSpecialNumbers` checks NaN magnitude, infinity sign flips, and signed-zero sign flips. `testRange` samples up to 100,000 raw encodings using a computed storage step, skips NaNs and infinities, and asserts `func(x, -x) == -x` and `func(x, x) == x`.

## Dependencies
The file includes `CPP/algorithm` for `max`, `FEnvSafeTest`, `FPMatcher`, `Test`, and `hdr/math_macros.h`.

## Integration Points
It is included by concrete `copysign*` smoke tests for multiple floating-point types. The sampled raw-bit loop gives type-generic coverage without duplicating source tests.

## Risks
The range check is sampled and does not inspect every encoding for wide types. NaN payload preservation is only lightly checked through `EXPECT_FP_EQ(aNaN, ...)`, not payload equality.

## Test/Build Signals
Passing tests indicate correct sign-bit transfer for special cases and broad finite sampled inputs across each instantiated `copysign` implementation.
