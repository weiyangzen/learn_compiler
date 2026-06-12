# Research: sources/linux/arch/sh/boards/mach-sh7763rdp/irq.c

## Purpose
RDP support code for the SH7763 evaluation board at `sources/linux/arch/sh/boards/mach-sh7763rdp/irq.c`, covering early board registration and interrupt plumbing.

## Important APIs/Data Structures
- Functions or entry points: `init_sh7763rdp_IRQ`.
- Key macros or constants: `INTC_BASE`, `INTC_INT2PRI7`, `INTC_INT2MSKCR`, `INTC_INT2MSKCR1`.

## Control Flow
The main flow is organized around `init_sh7763rdp_IRQ`. Callers enter through the public or static helper functions, which then touch registers, fill descriptor structures, or defer to architecture callbacks depending on the file's role.

## Dependencies
- Included headers: `<linux/init.h>`, `<linux/irq.h>`, `<asm/io.h>`, `<asm/irq.h>`, `<mach/sh7763rdp.h>`.
- Observed subsystem dependencies: `MMIO register access`, `IRQ core APIs`, `DMA subsystem types`, `GPIO and irqdomain helpers`.

## Integration Points
- Hooks the SH7763 RDP board into generic SH interrupt and platform-device registration paths.
- Call-level integration is visible through symbols such as `init_sh7763rdp_IRQ`.

## Risks
- Direct register programming makes ordering, address constants, and bit definitions critical; a single wrong value can break board bring-up or hang the bus.
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- DMA paths are concurrency-sensitive: stale residue tracking, ownership bugs, or bad address programming can corrupt memory outside the requesting device.

## Test/Build Signals
- Validation is mostly indirect through successful build integration and the absence of bring-up regressions on the targeted SH board or controller.
