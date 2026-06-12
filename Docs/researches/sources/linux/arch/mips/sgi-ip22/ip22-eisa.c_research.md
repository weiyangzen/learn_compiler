# Research: sources/linux/arch/mips/sgi-ip22/ip22-eisa.c

## Purpose
Initializes the EISA side of IP22 systems and bridges its interrupts into Linux IRQ handling. The implementation is organized around entry points like `ip22_eisa_intr`, `ip22_eisa_init`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `ip22_eisa_intr`, `ip22_eisa_init`. notable register or flag macros include `IP22_EISA_MAX_SLOTS`, `EISA_MAX_IRQ`, `EIU_MODE_REG`, `EIU_STAT_REG`, `EIU_PREMPT_REG`.

## Control Flow
Initialization creates platform-visible buses or devices, fills in resources or firmware properties, and leaves runtime ownership to the drivers bound against those objects.

## Dependencies
Direct dependencies include `linux/eisa.h`, `linux/types.h`, `linux/init.h`, `linux/irq.h`, `linux/kernel_stat.h`, `linux/signal.h`, `linux/sched.h`, `linux/interrupt.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because integration is mostly through the surrounding platform directory and the generic subsystem that invokes this file's callbacks.

## Risks
Resource or enumeration errors can misdescribe hardware to generic drivers, leading to probe failures or incorrect runtime bindings.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/eisa.h`, `linux/types.h`, `linux/init.h`, `linux/irq.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
