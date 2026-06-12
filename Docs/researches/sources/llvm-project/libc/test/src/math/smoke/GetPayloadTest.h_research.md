# Research: sources/llvm-project/libc/test/src/math/smoke/GetPayloadTest.h

## Purpose
This header validates getpayload-style functions that extract a NaN payload as a floating value and return -1 for non-NaN inputs.

## Important APIs/Data Structures
The fixture is GetPayloadTestTemplate<T>, using GetPayloadFunc as T (*)(const T *). funcWrapper passes an address as the C API requires. FPBits, Sign, quiet_nan, signaling_nan, and DECLARE_SPECIAL_CONSTANTS provide canonical NaNs and explicit payload encodings.

## Control Flow
testNonNaNs probes zeros, finite values, and infinities. testNaNs first checks default quiet and signaling NaNs, then conditionally constructs payloads such as 0x31, 0x15, 0x42, and 0x123 when the format has enough fraction bits.

## Dependencies
It depends on FEnvSafeTest, FPMatcher, UnitTest, FPBits payload constructors, and Sign.

## Integration Points
The LIST_GETPAYLOAD_TESTS macro lets each typed getpayload implementation reuse the same pointer-based tests.

## Risks
Payload bit layout differs by floating format, so conditional FRACTION_LEN guards are critical. The default signaling-NaN payload construction is also a risk area for formats backed by BigInt storage.

## Test/Build Signals
Test signals are -1 for every non-NaN class, zero payload for default quiet NaNs, and exact decoded payload values for quiet and signaling NaNs with positive and negative signs.
