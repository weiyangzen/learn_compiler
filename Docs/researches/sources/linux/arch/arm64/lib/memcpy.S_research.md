# Research: sources/linux/arch/arm64/lib/memcpy.S

## Purpose
This file implements optimized ARM64 `memcpy` and `memmove`, with both a generic unaligned algorithm and a MOPS-backed fast path when the CPU supports it.

## Important APIs/Data Structures
It exports `__memcpy`, `memcpy`, `__memmove`, and `memmove`. The main implementation bodies are `__pi_memcpy_generic` and `__pi_memcpy`. Internal state tracks forward versus backward copy decisions and multiple size-specialized subpaths.

## Control Flow
The generic path handles very small copies directly, medium copies with fixed-size blocks, and long copies with a 64-byte pipelined loop. It also contains a backward-copy path for overlap-safe memmove behavior. When `CONFIG_AS_HAS_MOPS` and `ARM64_HAS_MOPS` are both true, `__pi_memcpy` dispatches to `cpyp/cpym/cpye` instead.

## Dependencies
The file depends on assembler support and feature patching. It is one of the core objects selected by [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
This routine backs general kernel buffer copies and is also used indirectly by helpers like [`sources/linux/arch/arm64/lib/uaccess_flushcache.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/uaccess_flushcache.c). The aliasing of `memmove` to the same entrypoint makes overlap correctness part of this file's contract.

## Risks
Overlap handling is the primary risk because the same file serves both `memcpy` and `memmove`. The other risk is divergence between generic and MOPS paths, especially for corner sizes and unaligned endpoints.

## Test/Build Signals
Signals include assembly success, symbol exports for both memcpy and memmove aliases, and runtime tests covering small copies, large copies, overlap, and MOPS-capable hardware.
