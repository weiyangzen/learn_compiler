# Research: sources/linux/drivers/cpuidle/governors/haltpoll.c

## Purpose
Implements the `haltpoll` cpuidle governor used primarily in KVM guests, alternating between poll and halt states based on recent blocking behavior.

## Important APIs/Data Structures
- Tunables: `guest_halt_poll_ns`, `guest_halt_poll_shrink`, `guest_halt_poll_grow`, `guest_halt_poll_grow_start`, `guest_halt_poll_allow_shrink`.
- `haltpoll_select()`: chooses poll state 0 or halt state 1.
- `adjust_poll_limit()`: grows or shrinks `dev->poll_limit_ns`.
- `haltpoll_reflect()`: updates `last_state_idx` and adapts polling after non-poll sleeps.

## Control Flow
Initialization registers the governor only when paravirtual KVM support is present. Selection forces state 0 when the latency requirement is zero, otherwise chooses between state 0 and state 1 using `poll_limit_ns`, the previous state, and whether the prior poll reached its time limit. Reflection records the entered state and adjusts the per-CPU poll window based on observed block time, growing toward `guest_halt_poll_ns` or shrinking toward zero.

## Dependencies
Depends on cpuidle core governor APIs, KVM paravirtual detection, tracepoints for poll-window growth/shrink events, and the standard scheduler/timer helpers.

## Integration Points
Registers through `cpuidle_register_governor()` and uses the cpuidle core's `poll_limit_ns`, `poll_time_limit`, and latency-request plumbing. It assumes state 0 is a polling state and state 1 is a halting state.

## Risks
The algorithm is intentionally simple and tuned by module parameters, so bad parameter values can waste CPU in guests or hurt wake latency. It also assumes a two-state model; drivers with different layouts may behave poorly if selected with this governor.

## Test/Build Signals
Built only with `CONFIG_CPU_IDLE_GOV_HALTPOLL` and only registers at runtime when `kvm_para_available()` is true. Useful validation includes growth/shrink tracepoints and guest workloads that alternate short and long idle blocks.
