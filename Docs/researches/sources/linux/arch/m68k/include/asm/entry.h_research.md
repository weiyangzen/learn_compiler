# Research: sources/linux/arch/m68k/include/asm/entry.h

## Purpose
This header defines low-level m68k entry/exit assembly macros, interrupt-enable masks, and current-task access conventions used by exception, syscall, and context-switch code.

## Important APIs/Data Structures
The core content is the documented trap-frame stack layout plus the assembler macros `SAVE_ALL_SYS`, `SAVE_ALL_INT`, `RESTORE_USER` or `RESTORE_ALL`, `SAVE_SWITCH_STACK`, `RESTORE_SWITCH_STACK`, `RDUSP`, and `WRUSP`. It also exports `ALLOWINT`, `SWITCH_STACK_SIZE`, and the `GET_CURRENT` macro that resolves to `get_current` on MMU builds and nothing otherwise.

## Control Flow
Control flow is architecture- and CPU-family-specific. ColdFire with software A7 emulation has the most complex path, saving user and kernel stack pointers manually and fabricating a user-stack restore path. Modern ColdFire has a simpler separate-USP path, while classic m68k uses conventional frame save/restore macros. Interrupt entry uses `SAVE_ALL_INT`, syscall/exception entry uses `SAVE_ALL_SYS`, and return paths execute `rte`.

## Dependencies
It depends on `asm/setup.h`, `asm/page.h`, and for assembler consumers `asm/thread_info.h`. It also assumes matching definitions for pt-reg offsets, current-task register conventions, and the surrounding assembly entry code.

## Integration Points
This file is central to traps, syscalls, interrupt handlers, scheduler context switching, and any assembly that needs to recover or preserve task state.

## Risks
This is one of the highest-risk headers in the set: a small mismatch in frame layout, saved register order, or MMU/current-task convention can break the whole kernel. The multiple ColdFire variants add configuration-sensitive complexity.

## Test/Build Signals
Signals are successful assembly of low-level entry code and correct runtime behavior for interrupts, syscalls, user/kernel transitions, and context switches.
