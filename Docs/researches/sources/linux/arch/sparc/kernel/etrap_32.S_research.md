# Research: sources/linux/arch/sparc/kernel/etrap_32.S

## Purpose
Prepares a SPARC32 trap window and kernel stack frame before control enters higher-level trap handlers. It handles user-vs-kernel trap origin, invalid-window spills, user-window bookkeeping, and stack validation.

## Important APIs/Data Structures
- Defines `trap_setup` and supporting patch points `tsetup_patch*` and `tsetup_7win_patch*` for CPUs with different register-window counts.
- Uses `STORE_PT_ALL`, `STORE_WINDOW`, `LOAD_CURRENT`, and `SAVE_BOLIXED_USER_STACK`.
- Reads and updates per-thread fields such as `TI_UWINMASK` and `TI_W_SAVED`.

## Control Flow
- Determine whether the trap came from supervisor or user mode using `%psr`.
- Build a `pt_regs` frame on the current or derived kernel stack.
- If the trap window is invalid, spill either kernel-only windows or user windows, updating `%wim` and user window masks.
- For user spills, run `tsetup_srmmu_stackchk` to verify the user stack is aligned, mapped, and writable before storing the window.
- Return to the caller with `%sp` switched to the prepared kernel stack.

## Dependencies
- Depends on SPARC32 register-window macros, `thread_info` offsets, and SRMMU/LEON MMU register access macros.
- Coupled to `entry.S` through the expectation that trap-time `%l0-%l3` already hold `%psr/%pc/%npc/%wim`.

## Integration Points
- Called from SPARC32 trap stubs prior to C-level exception/interrupt handling.
- Maintains thread window state used later by signal handling, ptrace, and register-window flush logic.

## Risks
- Register-window code is architecture-fragile and relies on runtime patching for 7-window variants.
- Bad user stack detection must be exact; false negatives would fault while spilling, false positives lose user register state.

## Test/Build Signals
- Build signal is successful assembly with the expected macro/offset environment.
- Runtime signals include reliable trap entry from both user and kernel mode and stable handling of register-window overflow paths.
