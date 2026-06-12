# Research: sources/linux/arch/arm64/include/uapi/asm/byteorder.h

## Purpose
- Selects the public byte-order definition for ARM64 UAPI consumers.

## Important APIs/data structures
- Includes either `linux/byteorder/big_endian.h` or `linux/byteorder/little_endian.h` depending on `__AARCH64EB__`.

## Control flow
- Compile-time only; user and kernel code see the correct endianness macros after preprocessing.

## Dependencies
- Depends on architecture endianness macros and the generic Linux byte-order headers.

## Integration points
- This is the UAPI endianness declaration point for ARM64.

## Risks
- Endianness mis-selection would poison many seemingly unrelated ABIs because structure layouts and helper macros would all be interpreted incorrectly.

## Test/build signals
- Cross-endian builds are the main test signal.
