# Research: sources/linux/lib/crc/arm64/crc32-core.S

## Purpose
Implements arm64 assembly kernels for CRC32 LE, CRC32 BE, and CRC32C using hardware CRC instructions plus larger 4-way PMULL-assisted paths.

## Important APIs/Data Structures
- Provides scalar hardware entry points `crc32_le_arm64()`, `crc32c_le_arm64()`, and `crc32_be_arm64()`.
- Provides 4-way entry points `crc32_le_arm64_4way()`, `crc32c_le_arm64_4way()`, and `crc32_be_arm64_4way()`.

## Control Flow
Scalar entry points update CRCs using hardware CRC instructions. The 4-way paths process large buffers in interleaved lanes and fold results, with the C header advancing the pointer by `round_down(len, 64)` and handling residual bytes through scalar entry points.

## Dependencies
Depends on arm64 assembler support, hardware CRC32 capability, PMULL for 4-way folding, and kernel SIMD context management by callers.

## Integration Points
Declared and dispatched from `arm64/crc32.h`, and linked into `crc32.o` when arm64 CRC32 optimization is selected.

## Risks
The 4-way functions and C pointer arithmetic must agree on block granularity. Big-endian CRC32 support adds another bit-order path that must not share reflected constants accidentally.

## Test/Build Signals
Build signal is successful arm64 assembly and linkage. Runtime signals are KUnit CRC32 LE, CRC32 BE, and CRC32C tests on hardware with CRC32 and PMULL.
