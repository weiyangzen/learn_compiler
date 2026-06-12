# Research: sources/linux/lib/crc/x86/crc32c-3way.S

## Purpose
This x86_64 assembly file implements a long-buffer CRC32C routine that runs three independent CRC streams with hardware `crc32` instructions and combines them using PCLMULQDQ. It targets throughput beyond a single serial CRC32 instruction stream.

## Important APIs/data structures
The exported function is `crc32c_x86_3way(u32 crc, const u8 *buffer, size_t len)`. `SMALL_SIZE` is 200 bytes, below which the routine uses a simple serial tail path. `K_table` in `.rodata` contains PCLMUL constants for combining stream CRCs by chunk length.

## Control flow
The function aligns the buffer to an 8-byte boundary, then processes either full 128-qword-per-lane blocks or partial three-lane blocks. Each lane is updated with `crc32q`, with loop unrolling by four qwords. It uses `pclmulqdq` with constants from `K_table` to combine lane CRCs into one CRC, then repeats while enough data remains. The small/remainder path processes qwords, dword, word, and byte tails serially.

## Dependencies
It depends on x86_64 calling conventions, `linux/linkage.h` macros, SSE/PCLMUL register availability, and the C caller wrapping it in `kernel_fpu_begin()` and checking CPU features.

## Integration points
`crc32.h` declares this routine and calls it from `crc32c_arch()` for long buffers when AVX-512 VPCLMUL is not selected.

## Risks
The function assumes the caller has guaranteed x86_64, CRC32, PCLMUL, and usable FPU/SIMD state. The constants table must match the CRC32C reflected polynomial. Alignment and chunk accounting are delicate and can affect tails or memory safety if modified incorrectly.

## Test/build signals
Assembly build validates syntax and linkage. Runtime tests should compare CRC32C against the base path for unaligned buffers, lengths around 200 and 512 bytes, exact block boundaries, and large multi-block inputs.
