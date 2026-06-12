# Research: sources/linux/include/linux/bottom_half.h

## Purpose
This header provides the public helpers for disabling and enabling bottom halves, which prevents softirq processing on the current CPU while critical sections run.

## Important APIs and Data Structures
- `__local_bh_disable_ip(ip, cnt)` is external under `CONFIG_PREEMPT_RT` or `CONFIG_TRACE_IRQFLAGS`, otherwise it inlines to `preempt_count_add(cnt)` plus a compiler barrier.
- `local_bh_disable()` disables softirqs using `_THIS_IP_` and `SOFTIRQ_DISABLE_OFFSET`.
- `_local_bh_enable()` and `__local_bh_enable_ip()` are external enable primitives.
- `local_bh_enable_ip(ip)` and `local_bh_enable()` re-enable softirqs with explicit or current instruction pointer attribution.
- `local_bh_blocked()` exists for RT kernels and otherwise returns false.

## Control Flow
Callers enter a bottom-half critical section with `local_bh_disable()`, execute code that must not be interrupted by softirqs on the same CPU, then call `local_bh_enable()`. Debug and RT configurations route the disable path through out-of-line implementations so lockdep, tracing, and RT semantics can be enforced.

## Dependencies
The header includes `linux/instruction_pointer.h` for `_THIS_IP_` and `linux/preempt.h` for preempt-count operations and softirq offsets. It depends on `CONFIG_PREEMPT_RT` and `CONFIG_TRACE_IRQFLAGS` for implementation selection.

## Integration Points
Networking, timers, RCU-BH users, and lock implementations use these helpers to protect per-CPU or softirq-shared state. The IP-aware variants integrate with tracing and debug accounting.

## Risks
Disable/enable imbalance can leave softirqs blocked or allow reentry too early. Code inside BH-disabled regions must remain bounded. PREEMPT_RT changes the semantics enough that code relying on raw preempt-count behavior must use the public helpers rather than open-coding.

## Test/Build Signals
Build signals include normal, `CONFIG_TRACE_IRQFLAGS`, and `CONFIG_PREEMPT_RT` kernels. Runtime signals include lockdep/irqflags validation, softirq latency tests, networking stress, and absence of warnings for unbalanced preempt or softirq state.
