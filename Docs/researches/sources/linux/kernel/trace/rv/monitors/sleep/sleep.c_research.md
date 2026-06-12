# Research: sources/linux/kernel/trace/rv/monitors/sleep/sleep.c

## Purpose
Implements the runtime side of the `sleep` LTL per-task real-time application monitor; it checks that RT or PI-boosted RT tasks do not enter undesirable sleeps, while allowing selected waits, kernel-thread exits, IRQ/NMI wakeups, and priority-compatible wakeups.

## Important APIs/Data Structures
- `rv_this` or monitor-specific `struct rv_monitor` entry names the tracefs monitor `sleep` and exposes enable/disable callbacks.
- Event handlers map tracepoints to monitor events: abort_sleep, block_on_rt_mutex, clock_nanosleep, epoll_wait, futex_lock_pi, futex_wait, kernel_thread, kthread_should_stop, nanosleep flags, rt, sleep, wakeup source atoms.
- Runtime type: uses `rv/ltl_monitor.h`, per-task atoms, pulse/update helpers, and a generated Buchi automaton.
- Trace probes used by this source: sched_waking, sched_wakeup, sched_set_state_tp, contention_begin, contention_end, sched_kthread_stop, sys_enter, sys_exit.

## Control Flow
- `enable_sleep()` initializes the DA/HA/LTL monitor runtime and attaches trace probes: sched_waking, sched_wakeup, sched_set_state_tp, contention_begin, contention_end, sched_kthread_stop, sys_enter, sys_exit.
- Each tracepoint handler translates kernel tracepoint payloads into `sleep` automaton events or LTL atom changes.
- `disable_sleep()` detaches the same trace probes, clears the enabled flag where applicable, and destroys runtime monitor state.
- `register_sleep()` registers the monitor under the rtapp container; module exit unregisters it.

## Dependencies
- `RV`, `HAVE_SYSCALL_TRACEPOINTS`, `RV_MON_RTAPP`, and tracing of IRQ flags
- `trace/events/syscalls.h`, scheduler and lock tracepoints, futex UAPI definitions, and RT/deadline scheduler helpers

## Integration Points
- Registers with the RV core under the rtapp container.
- Uses the generated `sleep.h` automaton or LTL state code and the `sleep_trace.h` events through `rv_trace.h` when trace events are enabled.
- Exposes user control through the RV tracefs files created by the core RV interface.

## Risks
- the Kconfig warns that selecting TRACE_IRQFLAGS can have production overhead
- syscall atom handling must clear all transient wait atoms on syscall exit
- the kthread stop handler notes a possible race with other tracepoint handlers

## Test/Build Signals
- Build signal is successful compilation with the Kconfig dependencies and tracepoint prototypes available.
- Runtime signal is enabling `sleep` through tracefs, observing expected transition/error events, and disabling it without stale tracepoint callbacks.
