# Research: sources/linux/arch/s390/include/asm/entry-common.h

## Purpose
Supplies shared helpers for entering from and exiting to user mode on s390. It sits in the critical path for syscall, interrupt, and trap transitions.

## Important APIs/Data Structures
- `do_per_trap()`: visible helper or internal step that shapes how callers use this file.
- `debug_user_asce()`: visible helper or internal step that shapes how callers use this file.
- `pai_kernel_enter()`: visible helper or internal step that shapes how callers use this file.
- `clear_thread_flag()`: visible helper or internal step that shapes how callers use this file.
- `gs_load_bc_cb()`: visible helper or internal step that shapes how callers use this file.
- `load_user_fpu_regs()`: visible helper or internal step that shapes how callers use this file.
- `ARCH_S390_ENTRY_COMMON_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `ARCH_EXIT_TO_USER_MODE_WORK`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/sched.h>`, `<linux/audit.h>`, `<linux/randomize_kstack.h>`, `<linux/processor.h>`, `<linux/uaccess.h>`, `<asm/timex.h>`, `<asm/fpu.h>`, `<asm/pai.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `do_per_trap`, `debug_user_asce`, `pai_kernel_enter`, `clear_thread_flag`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Translation and control-register helpers are tightly coupled to low-level entry/MM code, making misuse catastrophic rather than recoverable.
- Bitfield mistakes can be silent until a rare address-space or fault path executes.
- Some helpers manipulate interrupt or preemption state, so call-site context rules matter.

## Test/Build Signals
Compile-time signal is the macro surface, especially `ARCH_S390_ENTRY_COMMON_H`, `ARCH_EXIT_TO_USER_MODE_WORK`, `arch_enter_from_user_mode`, `arch_exit_to_user_mode_work`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
