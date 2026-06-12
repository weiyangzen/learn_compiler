# Research: sources/linux/arch/nios2/kernel/entry.S

## Purpose
This assembly file implements exception, interrupt, trap, and syscall assembly entry paths for the Nios II port, in code paths that run before normal C services or directly on exception entry.

## Important APIs/Data Structures
- Primary assembly entry points include `inthandler`, `handle_trap`, `handle_system_call`, `ret_from_interrupt`, `sys_clone`, `__sys_clone3`.
- The file is built around dependencies from `<linux/sys.h>`, `<linux/linkage.h>`, `<asm/asm-offsets.h>`, `<asm/asm-macros.h>`, `<asm/thread_info.h>`, `<asm/errno.h>`.

## Control Flow
- Execution enters through `inthandler`, `handle_trap`, `handle_system_call`, `ret_from_interrupt`, `sys_clone`, `__sys_clone3` and then follows assembly labels and saved-register conventions rather than C call frames.
- Dispatch is table-driven, so hardware cause values are translated into handler entry points through static vectors.

## Dependencies
- Direct include dependencies are `<linux/sys.h>`, `<linux/linkage.h>`, `<asm/asm-offsets.h>`, `<asm/asm-macros.h>`, `<asm/thread_info.h>`, `<asm/errno.h>`, `<asm/setup.h>`, `<asm/entry.h>`.
- Compile-time behavior is gated by configuration symbols like `CONFIG_KGDB`, `CONFIG_PREEMPTION`, `CONFIG_NIOS2_ALIGNMENT_TRAP`.

## Integration Points
- This file sits on the main Nios II control path and depends on the architecture headers under `sources/linux/arch/nios2/include/asm/` and `sources/linux/arch/nios2/include/uapi/asm/`.
- Its externally visible behavior is coupled to the MM, trap, and ABI support code elsewhere in `sources/linux/arch/nios2/mm/` and `sources/linux/arch/nios2/kernel/`.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Assembly changes here execute before much diagnostic infrastructure exists, so failures often surface as boot hangs or opaque exception loops.

## Test/Build Signals
- Build behavior changes under configuration guards such as `CONFIG_KGDB`, `CONFIG_PREEMPTION`, `CONFIG_NIOS2_ALIGNMENT_TRAP`.
- Assembler output should export entry symbols such as `inthandler`, `handle_trap`, `handle_system_call`, `ret_from_interrupt`, `sys_clone`, `__sys_clone3`.
- The strongest runtime signal is a clean boot plus stable exception, syscall, and signal behavior on the target architecture.
