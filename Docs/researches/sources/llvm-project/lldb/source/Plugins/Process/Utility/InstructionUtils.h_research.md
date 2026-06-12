# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/InstructionUtils.h

## Purpose
`InstructionUtils.h` provides generic bit-manipulation helpers for instruction decoding and register-field extraction.

## Important APIs/data structures
Key inline APIs include `Bits64`, `Bits32`, `Bit32`, `Bit64`, `SetBits32`, `SetBit32`, `Rotr32`, `Rotl32`, `MaskUpToBit`, `BitCount`, `BitIsSet`, `BitIsClear`, `UnsignedBits`, and `SignedBits`.

## Control flow
The helpers use assertions for bit-range validity and then perform mask, shift, rotate, or sign-extension operations directly. `SignedBits` derives sign extension from `UnsignedBits`.

## Dependencies
It depends only on `<cassert>` and `<cstdint>` and is placed in `lldb_private`.

## Integration points
Architecture-specific utilities such as ARM helpers and Darwin register-context code include this file for common field operations.

## Risks
Because these routines are inline and low-level, off-by-one range handling affects many instruction decoders. Assertions may catch misuse in debug builds but not release builds.

## Test/build signals
Instruction decoder and emulator tests are the useful coverage. Edge cases include full-width masks, zero rotations, high-bit sign extension, and single-bit setters.
