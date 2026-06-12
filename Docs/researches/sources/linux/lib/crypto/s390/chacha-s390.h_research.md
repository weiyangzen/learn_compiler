# Research: sources/linux/lib/crypto/s390/chacha-s390.h

## Purpose
This header declares the s390 VX ChaCha20 assembly entry point for use by the architecture-specific ChaCha wrapper.

## Important APIs/Data Structures
It exposes `void chacha20_vx(u8 *out, const u8 *inp, size_t len, const u32 *key, const u32 *counter);`. The arguments pass output, input, byte length, the eight 32-bit key words, and the ChaCha counter/nonce words beginning at state word 12.

## Control Flow
There is no runtime control flow in the header. Its role is to make the assembly symbol visible to C code that has already chosen the optimized path.

## Dependencies
The declaration relies on kernel crypto integer types such as `u8` and `u32`, which are available through the including translation unit. It is paired with `chacha-s390.S`.

## Integration Points
`s390/chacha.h` includes this header and calls `chacha20_vx()` inside a kernel FPU critical section. The symbol must match the assembly ABI exactly.

## Risks
The header does not include type-definition headers itself, so it assumes include ordering from the wrapper. Signature drift between this declaration and assembly would be caught only by build/link behavior and runtime testing.

## Test/Build Signals
Successful s390 crypto builds verify the symbol declaration and linkage. Runtime ChaCha test vectors on VX-capable s390 verify the call contract.
