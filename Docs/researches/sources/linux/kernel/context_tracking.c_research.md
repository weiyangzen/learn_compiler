# Research: sources/linux/kernel/context_tracking.c

## Purpose
This file implements the generic context-tracking transitions used by RCU, vtime accounting, and nohz/full-dynticks code to know when a CPU is in kernel, user, guest, idle, IRQ, or NMI context. Its central job is to mark RCU extended quiescent states so RCU can stop depending on the periodic tick while a CPU is idle or running userspace/guest code.

## Important APIs and Data Structures
- `DEFINE_PER_CPU(struct context_tracking, context_tracking)` stores per-CPU state, nesting, NMI nesting, recursion, and active tracking flags.
- `ct_idle_enter()` / `ct_idle_exit()` are exported idle-loop transitions.
- `ct_irq_enter()` / `ct_irq_exit()` and `_irqson` wrappers route interrupt transitions through the NMI-style accounting helpers.
- `__ct_user_enter(enum ctx_state)` / `__ct_user_exit(enum ctx_state)` are the noinstr low-level user/guest transitions; `ct_user_enter()` / `ct_user_exit()` are obsolete IRQ-saving wrappers.
- `ct_cpu_track_user(int cpu)` and `context_tracking_init()` enable tracking on CPUs and activate `context_tracking_key`.
- Internal helpers `ct_kernel_exit_state()`, `ct_kernel_enter_state()`, `ct_kernel_exit()`, and `ct_kernel_enter()` update the atomic context state and nesting counters.

## Control Flow
Idle entry calls `ct_kernel_exit(false, CT_RCU_WATCHING + CT_STATE_IDLE)`, which decrements nesting and, at the outermost boundary, traces the RCU-watching transition, sets nesting to zero, increments the context state, and records task-idle state for Tasks RCU. Idle exit disables IRQs, reverses the state with `ct_kernel_enter()`, restores RCU watching, and resets nesting/NMI markers.

NMI and IRQ entry use `ct_nmi_enter()` to detect whether RCU was watching. If an interrupt hits an RCU-idle CPU, it first makes RCU watch the CPU, then sets NMI nesting so the matching exit can restore idleness. User and guest transitions are guarded by `context_tracking_recursion_enter()`; active CPUs perform vtime tracing and RCU EQS entry/exit, while inactive CPUs still update the context state so migrated exception returns remain consistent.

## Dependencies
The file depends on RCU internals (`rcu_is_watching_curr_cpu()`, `rcu_preempt_deferred_qs()`, `rcu_irq_work_resched()`), scheduler/current task state, hardirq/NMI context checks, lockdep IRQ assertions, vtime accounting, static keys, and tracepoints from `trace/events/rcu.h` and `trace/events/context_tracking.h`.

## Integration Points
Architecture entry code calls the noinstr user/guest functions near user-mode transitions. Idle loops and interrupt entry/exit paths call the idle and IRQ helpers. RCU reads the per-CPU `context_tracking` state to decide whether a CPU is in an extended quiescent state. `CONFIG_HAVE_TIF_NOHZ` integration sets `TIF_NOHZ` on `init_task` so later tasks inherit nohz context-tracking behavior.

## Risks
This code is highly sensitive to ordering and instrumentation constraints. Incorrect nesting, calling from the wrong IRQ state, or using RCU in the noinstr windows can corrupt RCU quiescent-state accounting. NMI/IRQ imbalance can leave RCU thinking an idle CPU is active or the reverse. The obsolete callable wrappers use IRQ save/restore paths that comments explicitly call unsafe for strict noinstr rules.

## Test and Build Signals
Build coverage is controlled mainly by `CONFIG_CONTEXT_TRACKING_IDLE`, `CONFIG_CONTEXT_TRACKING_USER`, `CONFIG_CONTEXT_TRACKING_USER_FORCE`, `CONFIG_NO_HZ_FULL`, and RCU debug options. The comments repeatedly identify `CONFIG_RCU_EQS_DEBUG=y` as the key runtime validation signal for changed entry/exit placement. Tracepoints (`rcu_watching`, `user_enter`, `user_exit`) and lockdep IRQ assertions are useful diagnostics during integration.
