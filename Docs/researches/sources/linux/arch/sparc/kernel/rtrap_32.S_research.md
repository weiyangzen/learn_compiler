# Research: sources/linux/arch/sparc/kernel/rtrap_32.S

## Purpose
This assembly file is the SPARC32 return-from-trap path. It decides whether to reschedule, deliver pending user-mode notifications, drain buffered register windows, validate return PCs, pull windows from user or kernel stacks when needed, and finally execute the `rett` back to user or kernel context.

## Important APIs/Data Structures
- Main labels: `ret_trap_entry`, `ret_trap_lockless_ipi`, `ret_trap_continue`, `ret_trap_kernel`, `srmmu_rett_stackchk`.
- Error/fixup labels: `ret_trap_unaligned_pc`, `ret_trap_user_stack_is_bolixed`, `ret_trap_pull_one_window`.
- Patch points: `rtrap_patch1`..`rtrap_patch5` and `rtrap_7win_patch1`..`rtrap_7win_patch5`.
- External C calls: `schedule`, `do_notify_resume`, `try_to_clear_window_buffer`, `do_memaccess_unaligned`, `window_ret_fault`.

## Control Flow
The entry path checks whether return is to privileged or user mode by testing `PSR_PS`. User-mode returns first look at `TI_FLAGS` for `_TIF_NEED_RESCHED`, calling `schedule` when necessary, then loop on `_TIF_DO_NOTIFY_RESUME_MASK` via `do_notify_resume`. After restoring PSR and handling pending buffered windows, the code loads user out registers and decides whether a live user window already exists. If not, it rotates `%wim`, branches into `srmmu_rett_stackchk`, and attempts to pull a window from the user stack while temporarily manipulating MMU fault state. Before the final `rett`, it validates PC/NPC alignment and diverts to `do_memaccess_unaligned` on bad values. Kernel returns perform a similar invalid-window check, possibly restore a window from the kernel stack, and then `rett` without user-notification logic.

## Dependencies
- SPARC register-window macros and thread-info layout.
- Low-level scheduling and signal-resume helpers implemented in C.
- SRMMU/LEON MMU register access and patch-time variants for window-count differences.

## Integration Points
This file is the assembly counterpart to `process_32.c` and `signal_32.c`: the C code manipulates `TI_FLAGS`, window buffers, and `pt_regs`, while this file consumes those fields to finish trap exit safely. `setup_32.c` runtime patching of CPU-specific instructions matches the published patch labels here.

## Risks
Return-from-trap code is exceptionally fragile. It mixes scheduler decisions, signal delivery, MMU probing, and register-window rotation in a tiny window before control returns to user mode. A bug here can manifest as irrecoverable trap loops, corrupted windows, or silent return to a misaligned PC. The patch labels also mean instruction count and placement are part of the ABI with boot-time patching code.

## Test/Build Signals
There are no direct tests. Build signals include the globally visible patch labels used by runtime patching. Runtime signals are correct reschedule/signal behavior on trap exit, stable user-window restoration, and absence of fallback faults like `window_ret_fault` or repeated unaligned-return handling.
