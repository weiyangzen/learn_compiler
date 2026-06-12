# Research: sources/linux/arch/parisc/kernel/traps.c

## Purpose
Acts as the central PARISC trap and fault dispatcher, including register dumps, breakpoint handling, page-fault routing, machine checks, and early IVT setup.

## Important APIs/Data Structures
- Functions: `printbinary()`, `print_gr()`, `print_fr()`, `show_regs()`, `do_show_stack()`, `show_stack()`, `is_valid_bugaddr()`, `die_if_kernel()`, `handle_gdb_break()`, `handle_break()`, `default_trap()`, `transfer_pim_to_trap_frame()`, `parisc_terminate()`, `handle_interruption()`, `fixup_exception()`, `parisc_acctyp()`.
- Key data structures: `struct pt_regs`, `struct unwind_frame_info`, `enum bug_trap_type`, `struct pdc_hpmc_pim_11`, `struct pdc_hpmc_pim_20`, `struct vm_area_struct`.
- Notable macros/constants: `RFMT`, `FFMT`, `PRINTREGS`, `parisc_printk_ratelimited`, `GDB_BREAK_INSN`.

## Control Flow
Low-level assembly lands here with a filled `pt_regs`. `handle_interruption()` first normalizes privilege/space assumptions, then switches on the interruption code to emulate special cases, signal user space, call helpers like `handle_unaligned()` or `do_page_fault()`, or terminate the kernel with detailed diagnostics.

## Dependencies
- Direct header dependencies include `<linux/sched.h>`, `<linux/sched/debug.h>`, `<linux/kernel.h>`, `<linux/string.h>`, `<linux/errno.h>`, `<linux/ptrace.h>`, `<linux/timer.h>`, `<linux/delay.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- This file sits on the path for everything from user SIGSEGVs to fatal machine checks, so regressions have architecture-wide impact.
- Fault-class decoding depends on subtle PARISC queue/space/PSW semantics.
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.
- Many behaviors are controlled through local constants such as `RFMT`, `FFMT`, `PRINTREGS`, `parisc_printk_ratelimited`, `GDB_BREAK_INSN`, so table or mask drift can be high impact.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
