# Research: sources/linux/arch/mips/sgi-ip30/ip30-console.c

## Purpose
Implements the early IP30 console path by polling IOC3 UART registers. The implementation is organized around entry points like `prom_putchar`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `prom_putchar`.

## Control Flow
The logic is usually simple and latency-sensitive: initialization chooses a console endpoint and the runtime path polls or writes hardware registers a character at a time.

## Dependencies
Direct dependencies include `linux/io.h`, `linux/processor.h`, `asm/sn/ioc3.h`, `asm/setup.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because the generic architecture reaches it through hooks such as `prom_putchar`.

## Risks
Console paths are simple but fragile because they are often used before scheduler, locking, or full driver support are available.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/io.h`, `linux/processor.h`, `asm/sn/ioc3.h`, `asm/setup.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
