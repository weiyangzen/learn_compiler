# Research: sources/linux/arch/arm64/include/asm/exception.h

## Purpose
Declares the arm64 exception-entry handlers and the C-side exception service routines used after vector entry.

## Important APIs/Data Structures
- Structs: `pt_regs`.
- Functions and entry points: `disr_to_esr`, `do_breakpoint`, `do_watchpoint`, `handle_bad_stack`, `el1t_64_sync_handler`, `el1t_64_irq_handler`, `el1t_64_fiq_handler`, `el1t_64_error_handler`, ....
- Important macros/constants: `__ASM_EXCEPTION_H`, `__exception_irq_entry`.

## Control Flow
This header outlines the major exception dispatch surface: EL1/EL0 sync, IRQ, FIQ, error vectors; specific handlers for aborts, undefined instructions, debug events, FP/SVE/SME access traps, syscalls, BTI/GCS faults, and SError.

## Dependencies
- Direct header dependencies: `<asm/esr.h>`, `<asm/ptrace.h>`, `<linux/interrupt.h>`.
- Configuration gates visible in this file: `CONFIG_HAVE_HW_BREAKPOINT`.

## Integration Points
Bridges low-level assembly vectors with C handlers across memory faults, debug traps, signals, and compat syscalls.

## Risks
Any signature drift here breaks the most sensitive kernel control flow: exception entry and recovery.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_HAVE_HW_BREAKPOINT`, so meaningful coverage depends on building the relevant arm64 configurations.
