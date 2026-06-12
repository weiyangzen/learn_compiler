# Research: sources/linux/include/linux/context_tracking.h

## Purpose
Declares context-tracking entry/exit helpers for transitions among kernel, user, guest, idle, IRQ, and exception contexts, primarily for RCU and virtual time accounting.

## Important APIs/Data Structures
User tracking APIs include `ct_cpu_track_user()`, `__ct_user_enter()`, `__ct_user_exit()`, `ct_user_enter()`, `ct_user_exit()`, `user_enter()`, `user_exit()`, IRQ-off variants, `exception_enter()`, `exception_exit()`, `context_tracking_guest_enter()`, and `context_tracking_guest_exit()`. Idle tracking APIs include `ct_idle_enter()`, `ct_idle_exit()`, `rcu_is_watching_curr_cpu()`, `ct_state_inc()`, `warn_rcu_enter()`, and `warn_rcu_exit()`.

## Control Flow
On user/guest entry, callers update context tracking state if the static key says tracking is enabled; exit paths restore kernel state. Exception entry temporarily exits non-kernel context unless the architecture handles user tracking off-stack. Idle helpers mark RCU watching state transitions and provide a warning path that temporarily makes RCU appear watching while reporting.

## Dependencies
The header depends on scheduler state, virtual time, `context_tracking_state.h`, instrumentation helpers, `asm/ptrace.h`, and config symbols `CONFIG_CONTEXT_TRACKING_USER`, `CONFIG_CONTEXT_TRACKING_USER_FORCE`, `CONFIG_CONTEXT_TRACKING_IDLE`, and architecture off-stack support.

## Integration Points
Entry/exit code, exception handlers, virtualization guest transitions, idle loops, RCU dynticks, and vtime accounting use these helpers to tell core subsystems whether the CPU is in an extended quiescent state.

## Risks
Missing or unbalanced enter/exit calls can make RCU believe a CPU is watching or quiescent incorrectly, causing stalls or false warnings. IRQ-off variants must be used in the right interrupt state. Stub behavior must keep non-tracking builds simple and safe.

## Test/Build Signals
Build with user and idle context tracking enabled and disabled. Runtime signals include clean RCU stall tests, vtime accounting correctness, syscall/user transitions, guest entry/exit, exception paths from user mode, and no context-tracking warnings.
