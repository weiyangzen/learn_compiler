# Research: sources/linux/arch/sh/boards/mach-x3proto/ilsel.c

## Purpose
Prototype-board support for the SH-X3 baseboard at `sources/linux/arch/sh/boards/mach-x3proto/ilsel.c`. The file deals with baseboard GPIO, interrupt selection, or platform registration.

## Important APIs/Data Structures
- Functions or entry points: `ilsel_offset`, `mk_ilsel_addr`, `mk_ilsel_shift`, `__ilsel_enable`, `ilsel_enable`, `ilsel_enable_fixed`, `ilsel_disable`.
- Exported symbols: `ilsel_enable`, `ilsel_enable_fixed`, `ilsel_disable`.
- Key macros or constants: `pr_fmt(fmt)`, `ILSEL_BASE`, `ILSEL_LEVELS`.

## Control Flow
The main flow is organized around `ilsel_offset`, `mk_ilsel_addr`, `mk_ilsel_shift`, `__ilsel_enable`, `ilsel_enable`, `ilsel_enable_fixed`, .... Callers enter through the public or static helper functions, which then touch registers, fill descriptor structures, or defer to architecture callbacks depending on the file's role.

## Dependencies
- Included headers: `<linux/init.h>`, `<linux/kernel.h>`, `<linux/module.h>`, `<linux/bitmap.h>`, `<linux/io.h>`, `<mach/ilsel.h>`.
- Observed subsystem dependencies: `MMIO register access`, `IRQ core APIs`.

## Integration Points
- Couples the SH-X3 prototype board files: GPIO handling depends on interrupt-level selection and board setup to expose usable devices.
- Call-level integration is visible through symbols such as `ilsel_enable`, `ilsel_enable_fixed`, `ilsel_disable`.

## Risks
- Direct register programming makes ordering, address constants, and bit definitions critical; a single wrong value can break board bring-up or hang the bus.
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.

## Test/Build Signals
- The source emits `printk`/`pr_*` diagnostics, so boot logs can confirm whether its setup path ran and whether controller state looked sane.
- Exported symbols imply link-time consumers across the architecture; unresolved-symbol or modpost failures are immediate integration signals.
