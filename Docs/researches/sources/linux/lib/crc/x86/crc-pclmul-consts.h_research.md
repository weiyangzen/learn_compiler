# Research: sources/linux/lib/crc/x86/crc-pclmul-consts.h

## Purpose
Defines x86 PCLMUL/VPCLMUL folding and reduction constants for accelerated CRC implementations.

## Important APIs/Data Structures
- Contains constant structures for CRC16 MSB, CRC32, CRC32C, CRC64 ECMA, and CRC64 NVMe style PCLMUL paths.
- Constants are consumed by the x86 PCLMUL template header and assembly template.

## Control Flow
The file has no executable control flow. Dispatch macros pass a selected constants object into PCLMUL helper calls, and the assembly template uses those constants while folding vector lanes.

## Dependencies
Depends on the constant layout expected by `crc-pclmul-template.h` and `crc-pclmul-template.S`.

## Integration Points
Included by x86 CRC-T10DIF, CRC32, and CRC64 dispatch headers and by generated assembly wrappers that instantiate PCLMUL functions.

## Risks
Constants are tightly bound to polynomial, CRC width, reflected mode, vector length, and reduction method. A mismatch can pass compilation while producing wrong checksums on only the accelerated path.

## Test/Build Signals
Build signal is x86 PCLMUL assembly compiling with these constants. Runtime signal is KUnit passing for all x86-accelerated CRC variants across SSE, AVX2, and AVX512-capable paths where available.
