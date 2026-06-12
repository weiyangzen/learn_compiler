# Research: sources/linux/arch/sh/include/asm/hw_irq.h

## Purpose
Declares low-level hardware IRQ helpers, vector programming contracts, and architecture IRQ setup hooks.

## Important APIs/Data Structures
- Primary callable routines include `register_ipr_controller`.
- Key data structures or typed layouts include `struct ipr_data`, `struct ipr_desc`, `enum (anonymous)`.
- Important macros and constants include `__ASM_SH_HW_IRQ_H`.
- Direct include dependencies visible in the file are `<linux/init.h>`, `<linux/sh_intc.h>`, `<linux/atomic.h>`.

## Control Flow
- The file's executable flow is concentrated in `register_ipr_controller`, which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<linux/init.h>`, `<linux/sh_intc.h>`, `<linux/atomic.h>`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- IRQ controller code and low-level entry paths depend on these constants or helpers to route and acknowledge interrupts correctly.

## Risks
- IRQ flag or controller bugs can lose interrupts, wedge the system in masked state, or recurse unexpectedly in entry code.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `register_ipr_controller`.
- File shape signal: this header is 36 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
