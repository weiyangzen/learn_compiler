# Research: sources/linux/lib/crc/powerpc/crc-t10dif.h

## Purpose
Provides PowerPC VMX/crypto dispatch for CRC-T10DIF acceleration.

## Important APIs/Data Structures
- Defines alignment constants `VMX_ALIGN`, `VMX_ALIGN_MASK`, and `VECTOR_BREAKPOINT`.
- Uses static key `have_vec_crypto`.
- Declares `__crct10dif_vpmsum()` and overrides `crc_t10dif_arch()` plus init hook.

## Control Flow
`crc_t10dif_arch()` falls back to generic unless vector crypto is available, the buffer is large enough, and kernel SIMD can be used. It handles an unaligned prefix generically, processes a vector-sized aligned body with `__crct10dif_vpmsum()` under the PowerPC SIMD section, then finishes any tail with the generic function. Module init enables the static key when CPU features include vector crypto.

## Dependencies
Depends on PowerPC SIMD helpers, preemption/uaccess safeguards, static branches, CPU feature flags, and the `crct10dif-vpmsum_asm.S` implementation.

## Integration Points
Included by `crc-t10dif-main.c` for PowerPC optimized builds. The assembly wrapper instantiates the shared VMX checksum template for T10DIF.

## Risks
Vector state handling is context-sensitive and must be guarded by `may_use_simd()`. Alignment splitting must not skip bytes around the VMX-aligned body. User-access and preemption includes signal sensitivity to kernel vector use rules.

## Test/Build Signals
Build signal is PPC optimized CRC-T10DIF linkage. Runtime signal is CRC-T10DIF KUnit success on vector-crypto capable PowerPC systems.
