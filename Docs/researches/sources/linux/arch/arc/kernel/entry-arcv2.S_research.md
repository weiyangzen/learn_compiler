# Research: sources/linux/arch/arc/kernel/entry-arcv2.S

## Purpose
Implements the ARCv2 vector table, core interrupt path, exception entry points, and ARCv2-specific return-from-exception logic.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
The file defines the vector table, funnels interrupts through `arch_do_IRQ`, routes memory/protection/misaligned faults into C handlers, includes common trap logic from `entry.S`, and then performs ARCv2-specific register and interrupt-context restoration in `restore_regs`.

## Dependencies
- Includes: <linux/linkage.h>   /* ARC_{ENTRY,EXIT} */, <asm/entry.h>       /* SAVE_ALL_{INT1,INT2,TRAP...} */, <asm/errno.h>, <asm/arcregs.h>, <asm/irqflags.h>, <asm/mmu.h>, "entry.S"

## Integration Points
Selected only for `CONFIG_ISA_ARCV2` builds by the ARC kernel Makefile. It depends on `entry.h`, `asm-offsets.h`, and the C fault/IRQ handlers declared elsewhere.

## Risks
This is correctness-critical boot and trap code. Even minor mistakes in IRQ disable semantics, AUX register handling, or delay-slot returns can produce silent corruption or non-returning faults.

## Test/Build Signals
Exercised on every ARCv2 interrupt, syscall, and exception. Build-time offset mismatches or runtime trap failures show up immediately.
