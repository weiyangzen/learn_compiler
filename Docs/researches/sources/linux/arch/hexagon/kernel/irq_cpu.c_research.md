# Research: sources/linux/arch/hexagon/kernel/irq_cpu.c

## Purpose
This file implements the first-level CPU interrupt controller model for Hexagon. It maps generic Linux IRQ chip operations onto Hexagon VM interrupt enable, disable, and end-of-interrupt primitives.

## Important APIs/Data Structures
Key routines are `mask_irq()`, `mask_irq_num()`, `unmask_irq()`, `eoi_irq()`, `set_wake()`, and `init_IRQ()`. The implementation uses VM interrupt operations such as `__vmintop_locdis`, `__vmintop_locen`, and `__vmintop_globen` and packages them into an IRQ chip that Linux can register during early boot.

## Control Flow
Mask and unmask requests translate directly to local VM interrupt disable or enable operations, while end-of-interrupt re-enables the interrupt globally. `init_IRQ()` wires the chip and handler into the generic IRQ core, and the stub `set_wake()` deliberately returns success to work around a driver expectation noted in the comment.

## Dependencies
The file depends on generic IRQ infrastructure from `<linux/interrupt.h>`, Hexagon IRQ numbering from `<asm/irq.h>`, and VM interrupt primitives from `<asm/hexagon_vm.h>`. Its semantics assume the VM is the actual interrupt delivery substrate.

## Integration Points
`setup.c` reaches generic init that ultimately requires `init_IRQ()`, and `smp.c` later builds higher-level IPI behavior on top of the IRQ framework established here. Drivers see this file indirectly through the generic IRQ layer.

## Risks
The `set_wake()` compatibility hack can hide real wake-capability limitations, and mistakes in EOI or masking semantics can cause lost interrupts or interrupt storms. Because this is the lowest visible IRQ layer, bugs propagate broadly across device and timer handling.

## Test/Build Signals
Build coverage comes from unconditional inclusion of `irq_cpu.o` in the Hexagon kernel Makefile. Runtime signals include successful timer interrupts, device IRQ delivery, and sane IRQ masking behavior under load.
