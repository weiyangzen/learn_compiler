# Research: sources/linux/arch/nios2/kernel/traps.c

## Purpose
This translation unit implements exception and trap entry declarations for the Nios II port and binds architecture-specific conventions to generic kernel subsystems.

## Important APIs/Data Structures
- Primary callable routines include `_send_sig`, `die`, `_exception`, `show_stack`, `breakpoint_c`, `handle_unaligned_c`.
- The file is built around dependencies from `<linux/sched.h>`, `<linux/sched/debug.h>`, `<linux/kernel.h>`, `<linux/signal.h>`, `<linux/export.h>`, `<linux/mm.h>`.

## Control Flow
- The source is organized around `_send_sig`, `die`, `_exception`, `show_stack`, `breakpoint_c`, `handle_unaligned_c`, which appear in the order callers or boot paths consume them.

## Dependencies
- Direct include dependencies are `<linux/sched.h>`, `<linux/sched/debug.h>`, `<linux/kernel.h>`, `<linux/signal.h>`, `<linux/export.h>`, `<linux/mm.h>`, `<linux/ptrace.h>`, `<asm/traps.h>`.
- Compile-time behavior is gated by configuration symbols like `CONFIG_NIOS2_ALIGNMENT_TRAP`.

## Integration Points
- This file sits on the main Nios II control path and depends on the architecture headers under `sources/linux/arch/nios2/include/asm/` and `sources/linux/arch/nios2/include/uapi/asm/`.
- Its externally visible behavior is coupled to the MM, trap, and ABI support code elsewhere in `sources/linux/arch/nios2/mm/` and `sources/linux/arch/nios2/kernel/`.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Build behavior changes under configuration guards such as `CONFIG_NIOS2_ALIGNMENT_TRAP`.
- Link-time visibility of routines like `_send_sig`, `die`, `_exception`, `show_stack`, `breakpoint_c`, `handle_unaligned_c` is a direct build signal for this file.
- The strongest runtime signal is a clean boot plus stable exception, syscall, and signal behavior on the target architecture.
