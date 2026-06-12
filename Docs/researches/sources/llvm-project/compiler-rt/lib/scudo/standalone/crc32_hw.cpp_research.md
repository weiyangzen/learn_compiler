# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/crc32_hw.cpp

## Purpose
`crc32_hw.cpp` provides the hardware-accelerated CRC32 checksum function used when the target compiler and CPU feature macros expose a CRC intrinsic.

## Important APIs/data structures
It defines `computeHardwareCRC32(u32 Crc, uptr Data)` under CRC-capable feature macros. For most targets it calls `CRC32_INTRINSIC(Crc, Data)`. For LoongArch it swaps/sign-casts arguments because that intrinsic has a different signature.

## Control flow
There is no runtime control flow in this file. Compile-time feature checks decide whether a hardware implementation is emitted. The allocator later tests symbol availability and platform capability before selecting hardware CRC.

## Dependencies
It includes `checksum.h`, which supplies `u32`, `uptr`, and `CRC32_INTRINSIC`.

## Integration points
`combined.h` chooses `Checksum::HardwareCRC32` during allocator initialization when both the compiled function and `hasHardwareCRC32()` are available.

## Risks
Incorrect feature macro handling can either omit a useful accelerated path or emit instructions unsupported by the runtime CPU. The LoongArch argument-order special case is a portability risk.

## Test/build signals
Architecture-specific builds with `__CRC32__`, `__SSE4_2__`, `__ARM_FEATURE_CRC32`, or `__loongarch__` validate compilation. Runtime checksum tests should compare hardware and software results.
