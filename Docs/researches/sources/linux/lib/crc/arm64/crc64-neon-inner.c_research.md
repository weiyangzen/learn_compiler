# Research: sources/linux/lib/crc/arm64/crc64-neon-inner.c

## Purpose
Implements the arm64 NEON/PMULL inner loop for accelerated CRC64 NVMe.

## Important APIs/Data Structures
- Defines `crc64_nvme_arm64_c(u64 crc, const u8 *p, size_t len)`.
- Uses vector constants `fold_consts_val` and `bconsts_val`.
- Provides PMULL helper wrappers over NEON polynomial multiplication intrinsics.

## Control Flow
The function folds 16-byte blocks into vector accumulators using PMULL, reduces the folded value with fixed constants, and returns the updated CRC64 NVMe value. Caller-side dispatch limits input to a 16-byte multiple and sends any tail to the generic CRC64 NVMe helper.

## Dependencies
Depends on `<asm/neon-intrinsics.h>`, arm64 FPU build flags from the Makefile, PMULL-capable hardware, and caller-side SIMD context protection.

## Integration Points
Called by `arm64/crc64.h` when input length is at least 128 bytes, PMULL is present, and SIMD is usable.

## Risks
This file is compiled with special FPU flags; incorrect flags can produce illegal kernel FP usage or build failures. The inner loop assumes the caller has already rounded the length down to a 16-byte multiple.

## Test/Build Signals
Build signals include successful compilation with `CC_FLAGS_FPU` and `-march=armv8-a+crypto`. Runtime signal is CRC64 NVMe KUnit passing on PMULL-capable arm64 systems.
