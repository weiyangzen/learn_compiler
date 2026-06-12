# Research: sources/linux/arch/mips/sgi-ip32/ip32-irq.c

## Purpose
Provides machine-specific support code for the sgi-ip32 platform. The implementation is organized around entry points like `flush_crime_bus`, `flush_mace_bus`, `crime_enable_irq`, `crime_disable_irq`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `flush_crime_bus`, `flush_mace_bus`, `crime_enable_irq`, `crime_disable_irq`, `crime_edge_mask_and_ack_irq`, `enable_macepci_irq`, `disable_macepci_irq`, `enable_maceisa_irq`. important local structures include `irq_chip`. notable register or flag macros include `MACEISA_AUDIO_INT`, `MACEISA_MISC_INT`, `MACEISA_SUPERIO_INT`, `ALLINTS`.

## Control Flow
Generic MIPS hook functions present here include `plat_irq_dispatch`, `arch_init_irq`. At runtime the hot path usually starts in the controller setup code, then moves into mask/unmask helpers and finally into the interrupt dispatch handlers that decode pending bits and call generic IRQ code.

## Dependencies
Direct dependencies include `linux/init.h`, `linux/kernel_stat.h`, `linux/types.h`, `linux/interrupt.h`, `linux/irq.h`, `linux/bitops.h`, `linux/kernel.h`, `linux/mm.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because the generic architecture reaches it through hooks such as `plat_irq_dispatch`, `arch_init_irq`.

## Risks
IRQ code is bit- and register-sensitive; a wrong mask, polarity, or dispatch decision usually causes hangs, spurious interrupts, or lost device events.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/init.h`, `linux/kernel_stat.h`, `linux/types.h`, `linux/interrupt.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
