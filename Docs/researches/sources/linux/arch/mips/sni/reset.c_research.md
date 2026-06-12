# Research: sources/linux/arch/mips/sni/reset.c

## Purpose
Provides C implementation logic for `sources/linux/arch/mips/sni/reset.c`, centered on `kb_wait` and the other file-local entry points that connect architecture code to Linux subsystems.

## Important APIs/Data Structures
- function `kb_wait()` calling `inb_p`
- function `sni_machine_restart()` calling `local_irq_disable, kb_wait, udelay`
- function `sni_machine_power_off()`

## Control Flow
- Top-level execution visible in this file follows the function order: `kb_wait()` -> `inb_p`; `sni_machine_restart()` -> `local_irq_disable, kb_wait, udelay, outb_p`; `sni_machine_power_off()`.

## Dependencies
- Included headers: `linux/delay.h`, `asm/io.h`, `asm/reboot.h`, `asm/sni.h`.

## Integration Points
- This file integrates by being compiled into the active architecture image and referenced by neighboring platform code.

## Risks
- Failure handling is coarse-grained in places, often escalating directly to restart, panic, or permanent halt rather than staged recovery.

## Test/Build Signals
- There are no local tests in the file; the main signals are successful compilation, link, and target-platform bring-up.
