# Research: sources/linux/arch/loongarch/include/asm/futex.h

## Purpose
Defines the LoongArch-side contract for futex atomic user-memory ops. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: __futex_atomic_op
- functions/hooks: arch_futex_atomic_op_inuser, futex_atomic_cmpxchg_inatomic, pagefault_disable, __futex_atomic_op, pagefault_enable
- inline ISA operations: move, add.w, or, and, xor

## Control Flow
Inline helpers issue LoongArch instructions directly (move, add.w, or, and, xor), so call flow stays short: the caller passes register or memory operands, the helper emits one or more ISA operations, and the result is returned immediately.

## Dependencies
- includes: <linux/futex.h>, <linux/uaccess.h>, <asm/asm-extable.h>, <asm/barrier.h>, <asm/errno.h>

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
