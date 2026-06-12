# Research: sources/linux/arch/mips/sibyte/swarm/setup.c

## Purpose
Handles platform setup for `sources/linux/arch/mips/sibyte/swarm/setup.c`, including machine identification, memory or device registration, and wiring generic MIPS hooks into board-specific behavior.

## Important APIs/Data Structures
- enum swarm_rtc_type
- function `*get_system_type()`
- function `swarm_be_handler()` calling `printk, __read_64bit_c0_register`
- function `read_persistent_clock64()` calling `xicor_get_time, m41t81_get_time, mktime64`
- function `update_persistent_clock64()` calling `xicor_set_time, m41t81_set_time`
- function `plat_mem_setup()` calling `bcm1480_setup, sb1250_setup, mips_set_be_handler`
- function `setleds()` calling `IOADDR, writeb`

## Control Flow
- Top-level execution visible in this file follows the function order: `*get_system_type()`; `swarm_be_handler()` -> `printk, __read_64bit_c0_register`; `read_persistent_clock64()` -> `xicor_get_time, m41t81_get_time, mktime64`; `update_persistent_clock64()` -> `xicor_set_time, m41t81_set_time`; `plat_mem_setup()` -> `bcm1480_setup, sb1250_setup, mips_set_be_handler, xicor_probe`; `setleds()` -> `IOADDR, writeb`.

## Dependencies
- Included headers: `linux/spinlock.h`, `linux/mm.h`, `linux/memblock.h`, `linux/init.h`, `linux/kernel.h`, `linux/console.h`, `linux/screen_info.h`, `linux/initrd.h`, `asm/irq.h`, `asm/io.h`.
- Externally supplied symbols referenced directly here include `void bcm1480_setup(void)`, `void sb1250_setup(void)`, `int xicor_probe(void)`, `int xicor_set_time(time64_t)`, `time64_t xicor_get_time(void)`, `int m41t81_probe(void)`.

## Integration Points
- This file integrates by being compiled into the active architecture image and referenced by neighboring platform code.

## Risks
- The code is tightly coupled to fixed hardware register layouts or address maps, so silent platform drift can break it without type-system protection.
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.

## Test/Build Signals
- There are no local tests in the file; the main signals are successful compilation, link, and target-platform bring-up.
