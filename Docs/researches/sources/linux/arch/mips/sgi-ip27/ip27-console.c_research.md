# Research: sources/linux/arch/mips/sgi-ip27/ip27-console.c

## Purpose
Provides the IP27 early firmware console write path through IOC3 UART registers. The implementation is organized around entry points like `prom_putchar`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `prom_putchar`. notable register or flag macros include `IOC3_CLK`, `IOC3_FLAGS`.

## Control Flow
The logic is usually simple and latency-sensitive: initialization chooses a console endpoint and the runtime path polls or writes hardware registers a character at a time.

## Dependencies
Direct dependencies include `asm/page.h`, `asm/setup.h`, `asm/sn/addrs.h`, `asm/sn/agent.h`, `asm/sn/klconfig.h`, `asm/sn/ioc3.h`, `linux/serial.h`, `linux/serial_core.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because the generic architecture reaches it through hooks such as `prom_putchar`.

## Risks
Console paths are simple but fragile because they are often used before scheduler, locking, or full driver support are available.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `asm/page.h`, `asm/setup.h`, `asm/sn/addrs.h`, `asm/sn/agent.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
