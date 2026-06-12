# Research: sources/linux/arch/loongarch/include/asm/hardirq.h

## Purpose
Defines the LoongArch-side contract for hard IRQ accounting. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: ack_bad_irq, NR_IPI, __ARCH_IRQ_STAT
- typedefs/aliases: __softirq_pending
- enums: ipi_msg_type
- functions/hooks: ack_bad_irq, DECLARE_PER_CPU_SHARED_ALIGNED

## Control Flow
There is little executable flow in this header. Its main effect is to shape how other LoongArch code compiles, what constants it uses, and which externally implemented helpers it is allowed to call.

## Dependencies
- includes: <linux/cache.h>, <linux/threads.h>, <linux/irq.h>
- externally provided symbols: ack_bad_irq

## Integration Points
Integrated by the interrupt and exception entry code, where the saved register frame, local IRQ state, vector dispatch, and deferred IRQ work all need a shared architecture vocabulary.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
