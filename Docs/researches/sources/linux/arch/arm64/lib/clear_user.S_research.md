# Research: sources/linux/arch/arm64/lib/clear_user.S

## Purpose
This file implements `__arch_clear_user`, the ARM64 primitive for clearing user memory while returning the number of bytes not cleared on fault.

## Important APIs/Data Structures
The exported API is `__arch_clear_user(void *addr, size_t sz)`. It uses `USER(...)` fixup annotations from `asm-uaccess.h`, MOPS set instructions when present, and end-pointer arithmetic in `x2` to compute residual bytes.

## Control Flow
The function computes the end address, tries a MOPS fast path, then falls back to 8-byte, 4-byte, 2-byte, and 1-byte stores using fault-aware unprivileged access instructions. Exception labels convert a faulting address into a residual byte count so the caller gets the standard uaccess return convention instead of a fatal exception.

## Dependencies
It depends on the ARM64 uaccess exception-table machinery in `<asm/asm-uaccess.h>` and is included in the lib build by [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
The function underpins user-copying and zeroing paths that need fault containment rather than kernel crashes. Its exception behavior aligns with the exception handling logic summarized in [`sources/linux/arch/arm64/mm/extable.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/mm/extable.c).

## Risks
Residual-byte accounting is the main correctness risk, especially through the fixup labels for short trailing stores and partially completed MOPS sequences. Any mismatch breaks user ABI expectations for partial clears after faults.

## Test/Build Signals
Signals include successful linkage of `__arch_clear_user`, correct exception table generation, and runtime tests that fault midway through a user range and observe accurate residual counts.
