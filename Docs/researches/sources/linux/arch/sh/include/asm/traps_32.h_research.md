# Research: sources/linux/arch/sh/include/asm/traps_32.h

## Purpose
Declares SH32 exception, bug-trap, and die handler entry points.

## Important APIs/Data Structures
- Primary callable routines include `do_divide_error`, `do_reserved_inst`, `do_illegal_slot_inst`, `do_exception_error`, `trigger_address_error`, `do_address_error`, `do_page_fault`.
- Important macros and constants include `__ASM_SH_TRAPS_32_H`, `lookup_exception_vector()`, `BUILD_TRAP_HANDLER(name)`, `TRAP_HANDLER_DECL`.
- Direct include dependencies visible in the file are `<linux/types.h>`, `<asm/mmu.h>`.

## Control Flow
- The file's executable flow is concentrated in `do_divide_error`, `do_reserved_inst`, `do_illegal_slot_inst`, `do_exception_error`, `trigger_address_error`, `do_address_error`, ..., which are the main entry points other SH code reaches.
- Inline or out-of-line assembly sequences are part of the control path, so register conventions and exception-table annotations matter as much as C structure.

## Dependencies
- Direct include dependencies are `<linux/types.h>`, `<asm/mmu.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_CPU_HAS_SR_RB`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.
- IRQ controller code and low-level entry paths depend on these constants or helpers to route and acknowledge interrupts correctly.

## Risks
- IRQ flag or controller bugs can lose interrupts, wedge the system in masked state, or recurse unexpectedly in entry code.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `do_divide_error`, `do_reserved_inst`, `do_illegal_slot_inst`, `do_exception_error`, `trigger_address_error`, `do_address_error`, ....
- File shape signal: this header is 64 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
