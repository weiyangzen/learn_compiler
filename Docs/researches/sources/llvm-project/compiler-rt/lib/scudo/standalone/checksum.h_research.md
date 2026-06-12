# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/checksum.h

## Purpose
This header declares Scudo checksum algorithms and compile-time hardware CRC intrinsic selection.

## Important APIs/Data Structures
It defines `enum class Checksum { BSD, HardwareCRC32 }`, the `CRC32_INTRINSIC` macro for x86, SSE4.2, ARM CRC, or LoongArch builds, inline `computeBSDChecksum`, `hasHardwareCRC32`, and weak `computeHardwareCRC32`.

## Control Flow
Preprocessor checks include the correct intrinsic header and bind `CRC32_INTRINSIC` to a 32-bit or 64-bit builtin via `FIRST_32_SECOND_64`. The BSD checksum rotates a 16-bit sum and adds each byte of an `uptr` value.

## Dependencies
It depends on Scudo `internal_defs.h`, compiler architecture feature macros, and intrinsic headers when hardware CRC support is compiled in.

## Integration Points
Chunk checksum computation includes this header to select either inline hardware CRC paths, out-of-line weak hardware CRC, or software BSD checksum.

## Risks
Hardware CRC macros indicate compile-time instruction availability, not necessarily runtime CPU support; callers must combine them with runtime checks when needed. The weak function requires correct linkage where hardware CRC is provided separately.

## Test/Build Signals
Successful compilation across architectures and valid chunk checksum tests signal that software and hardware checksum declarations are coherent.
