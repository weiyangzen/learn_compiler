# Research: sources/linux/arch/mips/include/asm/bitops.h

## Purpose
For more details.

## Important APIs/Data Structures
Functions/macros: set_bit, clear_bit, clear_bit_unlock, change_bit, test_and_set_bit_lock, test_and_set_bit, test_and_clear_bit, test_and_change_bit, xor_unlock_is_negative_byte, __clear_bit_unlock, __fls, __ffs.
Important macros/constants: _ASM_BITOPS_H, __bit_op, __test_bit_op.

## Control Flow
There is no runtime control path inside the header itself; instead, callers include it to inline address calculations, feature tests, barrier sequences, or register definitions at compile time.
The effective flow is driven by preprocessor conditionals around macros such as _ASM_BITOPS_H, __bit_op, __test_bit_op.

## Dependencies
Direct includes: linux/bits.h, linux/compiler.h, linux/types.h, asm/asm.h, asm/barrier.h, asm/byteorder.h, asm/compiler.h, asm/cpu-features.h, asm/sgidefs.h, asm-generic/bitops/non-atomic.h, asm-generic/bitops/fls64.h, asm-generic/bitops/ffz.h, ....

## Integration Points
This header integrates broadly across MIPS architecture code by centralizing constants or inline helpers that other subsystems include directly.

## Risks
Hardware register assumptions are platform-specific; a wrong constant, mapping, or CPU-feature assumption can produce silent early-boot hangs.

## Test/Build Signals
There are no self-contained tests in this file; the main validation signal is successful configuration, preprocessing, and kernel or image build for the affected MIPS targets.
Breakage typically appears as compile errors, inline asm constraint failures, or subtle runtime regressions in code paths that include this header.
