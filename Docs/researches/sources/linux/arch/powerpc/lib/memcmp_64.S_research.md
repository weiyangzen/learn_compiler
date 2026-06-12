# Research: sources/linux/arch/powerpc/lib/memcmp_64.S

## Purpose
This file is the optimized 64-bit PowerPC `memcmp` implementation, with separate strategies for equal and unequal alignment and optional VMX acceleration for large buffers.

## Important APIs/Data Structures
The public API is the exported `memcmp` symbol. Important internal structures are the register aliases for staged compare lanes, the `ENTER_VMX_OPS` / `EXIT_VMX_OPS` wrappers, and the same-offset versus different-offset comparison families.

## Control Flow
Very short comparisons use a byte loop. Otherwise the routine first decides whether the two pointers share the same 8-byte alignment. Same-offset comparisons align both pointers, compare 8-byte words, escalate to a 32-byte unrolled scalar loop, and optionally switch to VMX when length exceeds 4 KiB and the CPU advertises `CPU_FTR_ARCH_207S`. Different-offset comparisons first align only the left operand, then either use scalar logic or a VMX permute-based loop that reconstructs unaligned 16-byte chunks. If a mismatch is found, the function returns `1` or `-1` according to the first unequal lane.

## Dependencies
It depends on PowerPC endianness-specific load forms, optional Altivec support, VMX state-management helpers, and feature-fixup macros.

## Integration Points
This file is the PPC64 `memcmp` backend selected by `memcmp_$(BITS).o` when KASAN is not replacing the architecture implementation.

## Risks
The implementation is optimized around alignment, page-boundary safety, and vector-state transitions. The special `<8 byte` page-crossing guard shows that avoiding speculative over-read faults is part of the correctness contract.

## Test/Build Signals
The makefile links this object into non-KASAN builds. There is no standalone test, but the file includes runtime feature dispatch points and exported symbol linkage as its primary signals.
