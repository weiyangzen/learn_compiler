# Research: sources/linux/arch/mips/alchemy/common/irq.c

## Purpose
This file implements Alchemy interrupt-controller support. It covers both the older dual interrupt-controller model used by Au1000 through Au1200 and the Au1300 GPIC model, including IRQ type programming, masking, dispatch, priority assignment, and suspend/resume preservation.

## Important APIs/Data Structures
The key structure is `struct alchemy_irqmap`, with static per-CPU irq maps describing Linux IRQ number, trigger type, priority, and whether an Au1300 source is internal.
Important APIs are `arch_init_irq()`, `plat_irq_dispatch()`, `au1300_pinfunc_to_gpio()`, `au1300_pinfunc_to_dev()`, `au1300_set_irq_priority()`, and `au1300_set_dbdma_gpio()`.
There are two `irq_chip` implementations for legacy IC0/IC1 and one for the Au1300 GPIC, plus syscore PM handlers for both controller families.

## Control Flow
`arch_init_irq()` dispatches by CPU type. Older parts go through `au1000_init_irq()`, which initializes both interrupt controllers, registers every possible source as `IRQ_TYPE_NONE`, applies the fixed priority/type map, and installs chained handlers for the four IC request lines into the MIPS CPU interrupt block. Au1300 goes through `alchemy_gpic_init_irq()`, which disables and acknowledges all banks, registers every GPIC source, applies known on-chip source settings, and chains the CPU IRQ lines to the GPIC priority-encoder dispatcher. `plat_irq_dispatch()` is the final CPU-level bridge into `do_IRQ()`.

## Dependencies
It depends on the MIPS CPU IRQ core, Alchemy register definitions, Au1300 GPIO/GPIC helpers, and syscore PM infrastructure.

## Integration Points
Board code later calls `irq_set_irq_type()` on Alchemy GPIO interrupt lines, relying on the chips and handlers installed here. PM code depends on the saved controller state. Au1300 multifunction pins also cross over into GPIO and DBDMA setup through the exported helpers.

## Risks
The interrupt maps are static board/SoC policy encoded in C, so a wrong trigger type or priority can create hard-to-debug runtime faults. The GPIC path assumes the priority encoder always yields a valid pending source. Wakeup support on legacy IC1 is limited to GPIO 0-7, which is a hardware constraint the API exposes only indirectly.

## Test/Build Signals
A correct boot should install MIPS CPU chained handlers and allow early board code to retarget GPIO IRQ polarity successfully. Suspend/resume correctness is also a practical signal because this file saves and restores controller state explicitly.
