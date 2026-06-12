# Research: sources/linux/arch/arm64/include/asm/arm-cci.h

## Purpose
This header provides the arm64 answer to whether the platform supports secure CCI access. In this implementation the answer is always no.

## Important APIs/Data Structures
- The only API is `platform_has_secure_cci_access()`, a static inline returning `false`.

## Control Flow
- No dynamic control flow beyond the constant return value.

## Dependencies
- None beyond the include guard and the expectation that callers include this header when checking CCI security access policy.

## Integration Points
- Used by code that needs an architecture-specific answer about secure access to ARM CCI interconnect programming.
- The constant false value documents arm64's default policy in this tree.

## Risks
- If a future arm64 platform needs secure CCI access support, this hard-coded answer must be revisited.
- Callers may incorrectly assume the API can vary at runtime when it is currently compile-time constant.

## Test/Build Signals
- Build-time inclusion is effectively the only signal.
- Runtime behavior is trivial because the function is constant-folded to false.
