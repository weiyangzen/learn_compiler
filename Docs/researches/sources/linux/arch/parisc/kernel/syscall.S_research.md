# Research: sources/linux/arch/parisc/kernel/syscall.S

## Purpose
Defines the privileged gateway page, main syscall entry path, lightweight user atomic helpers, and generated syscall tables.

## Important APIs/Data Structures
- Assembly-visible labels: `linux_gateway_page`, `lws_entry`, `set_thread_pointer`, `linux_gateway_entry`, `syscall_nosys`, `tracesys`, `tracesys_next`, `tracesys_exit`, `tracesys_sigexit`, `lws_start`, `lws_exit_noerror`, `lws_wouldblock`, `lws_pagefault`, `lws_fault`, `lws_exit_nosys`, `lws_exit`, `lws_compare_and_swap64`, `lws_compare_and_swap32`, `lws_compare_and_swap`, `lws_compare_and_swap_2`.
- Notable macros/constants: `KILL_INSN`, `__NR_lws_entries`, `LWS_ENTRY`, `__SYSCALL_WITH_COMPAT`, `__SYSCALL`.

## Control Flow
Execution enters through the fixed gateway page, flips required space registers into kernel context, saves user register state into task pt_regs, loads the kernel stack, and branches into traced or normal syscall handling. Separate in-page helpers implement atomic compare/exchange/store operations without a full C-level syscall path.

## Dependencies
- Direct header dependencies include `<asm/asm-offsets.h>`, `<asm/unistd.h>`, `<asm/errno.h>`, `<asm/page.h>`, `<asm/psw.h>`, `<asm/thread_info.h>`, `<asm/assembly.h>`, `<asm/processor.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- Gateway offsets and instruction sequences are userspace ABI for libc, TLS setup, and debuggers.
- Privilege transitions, pagefault-disable handling, and user-memory access on the gateway page are high-impact failure points.
- Assembly entry code is offset- and ABI-sensitive; register-save or instruction-sequence drift can break callers catastrophically.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
