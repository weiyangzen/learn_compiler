# Research: sources/linux/include/crypto/nh.h

## Purpose
This header defines constants and the function prototype for the NH hash primitive used by polynomial MAC constructions such as Adiantum-related hashing.

## Important APIs and Data Structures
Constants describe NH pair stride, message unit, number of passes, hash output bytes, message words/bytes, and key words/bytes. `nh()` hashes a message with a u32 key and writes a multi-pass u64 result.

## Control Flow
Callers provide a pre-expanded NH key, a message buffer, its length, and an output array. The implementation processes message words in fixed strides and produces four 64-bit pass accumulators.

## Dependencies
The header depends on Linux integer types.

## Integration Points
NH is used as a low-level primitive by higher-level crypto modes that need fast universal hashing. Architecture-specific implementations can share the same prototype and constants.

## Risks
Message length handling and key sizing must match the constants; the primitive is not a standalone MAC without higher-level keying/finalization. Endian interpretation of message words must remain consistent across implementations.

## Test and Build Signals
Signals include NH known-answer tests, generic versus accelerated equivalence, boundary lengths around `NH_MESSAGE_BYTES`, and builds of modes using NH.
