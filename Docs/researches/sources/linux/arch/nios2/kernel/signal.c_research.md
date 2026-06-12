# Research: sources/linux/arch/nios2/kernel/signal.c

## Purpose
This translation unit implements signal ABI constants and frame layout for the Nios II port and binds architecture-specific conventions to generic kernel subsystems.

## Important APIs/Data Structures
- Primary callable routines include `rt_restore_ucontext`, `do_rt_sigreturn`, `rt_setup_ucontext`, `setup_rt_frame`, `handle_signal`, `do_signal`.
- Key types or state carriers include `rt_sigframe`.
- Important macros and constants include `_BLOCKABLE`.
- The file is built around dependencies from `<linux/signal.h>`, `<linux/errno.h>`, `<linux/ptrace.h>`, `<linux/uaccess.h>`, `<linux/unistd.h>`, `<linux/personality.h>`.

## Control Flow
- The source is organized around `rt_restore_ucontext`, `do_rt_sigreturn`, `rt_setup_ucontext`, `setup_rt_frame`, `handle_signal`, `do_signal`, which appear in the order callers or boot paths consume them.
- Control flow includes switch-based decoding of architecture causes, flags, or operation selectors.

## Dependencies
- Direct include dependencies are `<linux/signal.h>`, `<linux/errno.h>`, `<linux/ptrace.h>`, `<linux/uaccess.h>`, `<linux/unistd.h>`, `<linux/personality.h>`, `<linux/resume_user_mode.h>`, `<asm/ucontext.h>`.

## Integration Points
- This file sits on the main Nios II control path and depends on the architecture headers under `sources/linux/arch/nios2/include/asm/` and `sources/linux/arch/nios2/include/uapi/asm/`.
- Its externally visible behavior is coupled to the MM, trap, and ABI support code elsewhere in `sources/linux/arch/nios2/mm/` and `sources/linux/arch/nios2/kernel/`.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Link-time visibility of routines like `rt_restore_ucontext`, `do_rt_sigreturn`, `rt_setup_ucontext`, `setup_rt_frame`, `handle_signal`, `do_signal` is a direct build signal for this file.
- The strongest runtime signal is a clean boot plus stable exception, syscall, and signal behavior on the target architecture.
