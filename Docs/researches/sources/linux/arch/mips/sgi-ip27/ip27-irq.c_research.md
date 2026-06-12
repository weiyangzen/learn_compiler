# Research: sources/linux/arch/mips/sgi-ip27/ip27-irq.c

## Purpose
Provides machine-specific support code for the sgi-ip27 platform. The implementation is organized around entry points like `alloc_level`, `enable_hub_irq`, `disable_hub_irq`, `setup_hub_mask`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `alloc_level`, `enable_hub_irq`, `disable_hub_irq`, `setup_hub_mask`, `set_affinity_hub_irq`, `hub_domain_alloc`, `hub_domain_free`, `ip27_do_irq_mask0`. important local structures include `hub_irq_data`, `irq_chip`.

## Control Flow
Generic MIPS hook functions present here include `arch_init_irq`. At runtime the hot path usually starts in the controller setup code, then moves into mask/unmask helpers and finally into the interrupt dispatch handlers that decode pending bits and call generic IRQ code.

## Dependencies
Direct dependencies include `linux/interrupt.h`, `linux/irq.h`, `linux/irqdomain.h`, `linux/ioport.h`, `linux/kernel.h`, `linux/bitops.h`, `linux/sched.h`, `asm/io.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because the generic architecture reaches it through hooks such as `arch_init_irq`.

## Risks
IRQ code is bit- and register-sensitive; a wrong mask, polarity, or dispatch decision usually causes hangs, spurious interrupts, or lost device events.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/interrupt.h`, `linux/irq.h`, `linux/irqdomain.h`, `linux/ioport.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
