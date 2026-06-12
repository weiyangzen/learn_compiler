# Research: sources/linux/arch/mips/sgi-ip22/ip22-int.c

## Purpose
Provides machine-specific support code for the sgi-ip22 platform. The implementation is organized around entry points like `enable_local0_irq`, `disable_local0_irq`, `enable_local1_irq`, `disable_local1_irq`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `enable_local0_irq`, `disable_local0_irq`, `enable_local1_irq`, `disable_local1_irq`, `enable_local2_irq`, `disable_local2_irq`, `enable_local3_irq`, `disable_local3_irq`. important local structures include `sgint_regs`, `irq_chip`. notable register or flag macros include `SGI_INTERRUPTS`.

## Control Flow
Generic MIPS hook functions present here include `plat_irq_dispatch`, `arch_init_irq`. At runtime the hot path usually starts in the controller setup code, then moves into mask/unmask helpers and finally into the interrupt dispatch handlers that decode pending bits and call generic IRQ code.

## Dependencies
Direct dependencies include `linux/types.h`, `linux/init.h`, `linux/kernel_stat.h`, `linux/interrupt.h`, `linux/ftrace.h`, `asm/irq_cpu.h`, `asm/sgi/hpc3.h`, `asm/sgi/ip22.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because the generic architecture reaches it through hooks such as `plat_irq_dispatch`, `arch_init_irq`.

## Risks
IRQ code is bit- and register-sensitive; a wrong mask, polarity, or dispatch decision usually causes hangs, spurious interrupts, or lost device events.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/types.h`, `linux/init.h`, `linux/kernel_stat.h`, `linux/interrupt.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
