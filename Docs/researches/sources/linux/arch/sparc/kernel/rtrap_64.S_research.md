# Research: sources/linux/arch/sparc/kernel/rtrap_64.S

## Purpose
This assembly file implements SPARC64 trap return. It arbitrates between kernel and user returns, handles rescheduling and notify-resume work with interrupts held off, repairs user register windows, restores deferred FPU state, reconstructs trap-global state, and performs the final `retry` back into the appropriate trap level.

## Important APIs/Data Structures
- Main labels: `rtrap_irq`, `rtrap`, `rtrap_xcall`, `to_user`, `to_kernel`, `rt_continue`, `kern_rtt`.
- Work handlers: `__handle_preemption`, `__handle_user_windows`, `__handle_userfpu`, `__handle_signal`.
- User restore labels: `user_rtt_restore`, `user_rtt_fill_fixup*`.
- External C calls: `schedule` or `schedule_user`, `fault_in_user_windows`, `do_notify_resume`, `preempt_schedule_irq`.
- Patch sections: `.sun_m7_1insn_patch`, `.sun4v_2insn_patch`, `.sun4v_1insn_patch`, `.fast_win_ctrl_1insn_patch`.

## Control Flow
The file begins by extracting `%pil` from saved `%tstate` and optionally tracing IRQ re-enable. If the return target is user mode, it clears `PSTATE_IE`, drops `%pil`, and atomically checks `TI_FLAGS` for `_TIF_USER_WORK_MASK`. It loops through preemption, notify-resume, buffered user-window draining, and deferred FPU restoration before proceeding. Signal delivery can rewrite saved `%tstate`, so the code reloads it afterward. `rt_continue` restores globals, switches back to trap globals, restores ins, `%y`, `%tstate`, `%tpc`, and `%tnpc`, reprograms MMU context for user returns, and manipulates window-state registers before either filling/restoring a user register window or returning straight to the kernel path. Kernel returns optionally run preempt-on-IRQ-exit logic and lazy FPU restore from thread-info FPSAVE stacks before rejoining the normal restore path.

## Dependencies
- SPARC64 trap-state layout and MMU ASI interfaces.
- Context-tracking option `CONFIG_CONTEXT_TRACKING_USER`.
- Runtime patching from `setup_64.c` for sun4v, fast window control, and M7 ADI-sensitive sequences.
- Thread-info fields such as `TI_FLAGS`, `TI_WSAVED`, `TI_FPDEPTH`, `TI_FPSAVED`, `TI_GSR`, and `TI_XFSR`.

## Integration Points
This file is tightly coupled to `process_64.c` (`fault_in_user_windows()`), `signal_64.c` (`do_notify_resume()`), scheduler preemption code, and the patching machinery in `setup_64.c`. It is also where ADI-sensitive `PSTATE_MCDE` restoration hooks are inserted for M7-class chips.

## Risks
This is one of the most architecture-sensitive files in the set. It mixes trap-level register restores, MMU context switching, deferred FPU stack replay, preemption, signal delivery, and dynamic instruction patching. A small control-flow or register mistake can break all user-mode returns. The multiple patch sections also mean correctness depends on exact instruction placement and runtime replacement.

## Test/Build Signals
Build signals include multiple patch sections consumed by `setup_64.c` and conditional scheduler selection under `CONFIG_CONTEXT_TRACKING_USER`. Runtime signals are stable user and kernel trap exits, correct preemption and signal handling on IRQ return, and reliable restoration of lazy FPU/window state.
