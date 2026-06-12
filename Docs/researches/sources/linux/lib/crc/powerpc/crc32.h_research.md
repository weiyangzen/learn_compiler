# Research: sources/linux/lib/crc/powerpc/crc32.h

## Purpose
Provides PowerPC VMX/crypto dispatch for CRC32C acceleration while leaving CRC32 LE and BE on generic paths.

## Important APIs/Data Structures
- Defines VMX alignment constants and `VECTOR_BREAKPOINT`.
- Uses static key `have_vec_crypto`.
- Declares `__crc32c_vpmsum()` and overrides `crc32c_arch()`, init hook, and optimization reporting.

## Control Flow
CRC32C dispatch falls back to generic unless vector crypto is enabled, input length exceeds the breakpoint, and SIMD use is allowed. It handles any prefix before 16-byte alignment generically, processes the aligned main region with `__crc32c_vpmsum()` inside a SIMD section, then processes the tail generically. `crc32_le_arch` and `crc32_be_arch` are explicit base mappings.

## Dependencies
Depends on PowerPC SIMD and CPU feature helpers, static branches, preemption handling, and `crc32c-vpmsum_asm.S`.

## Integration Points
Included by `crc32-main.c` when PPC CRC32 architecture optimization is selected. Reports only `CRC32C_OPTIMIZATION` because regular CRC32 is not optimized in this header.

## Risks
The high breakpoint avoids overhead on small buffers; changing it may regress performance. SIMD availability checks must be correct for interrupt and preemption contexts.

## Test/Build Signals
Build signal is PPC `crc32.o` linking the VPMSUM assembly. Runtime signal is CRC32C KUnit success and optional benchmark improvement for large buffers.
