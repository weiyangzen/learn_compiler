# Research: sources/linux/kernel/sched/features.h

## Purpose

This header declares the scheduler feature switches consumed through the `SCHED_FEAT(name, default)` macro. It is a feature table rather than normal C declarations: the includer defines `SCHED_FEAT` to generate enums, names, static keys, debugfs state, or default masks. The file centralizes defaults for fair scheduling placement, wakeup behavior, tick handling, balancing, utilization estimation, and RT migration/runtime options.

## Important APIs/Data Structures

- `SCHED_FEAT(PLACE_LAG, true)`, `PLACE_DEADLINE_INITIAL`, `PLACE_REL_DEADLINE`, `RUN_TO_PARITY`, and `PREEMPT_SHORT` define EEVDF-oriented CFS placement and preemption behavior.
- `NEXT_BUDDY`, `PICK_BUDDY`, and `CACHE_HOT_BUDDY` tune buddy-task selection and migration hotness.
- `DELAY_DEQUEUE` and `DELAY_ZERO` control delayed CFS dequeue behavior for lag accounting.
- `HRTICK` and `HRTICK_DL` default from `CONFIG_HRTIMER_REARM_DEFERRED`.
- `TTWU_QUEUE` defaults off for `CONFIG_PREEMPT_RT` and on otherwise.
- `RT_PUSH_IPI` is emitted only under `HAVE_RT_PUSH_IPI`.
- `RT_RUNTIME_SHARE`, `LB_MIN`, `ATTACH_AGE_LOAD`, `WA_*`, `UTIL_EST`, `LATENCY_WARN`, `NI_RANDOM`, and `NI_RATE` cover miscellaneous RT, load balancing, wake-affine, utilization, latency, and new-idle behavior.

## Control Flow

There is no runtime control flow in this file. Its behavior depends on preprocessing: each `SCHED_FEAT` invocation is expanded by whichever scheduler implementation header or source includes it. Conditional compilation chooses defaults for high-resolution tick support, remote wakeup queueing under RT kernels, and RT push IPI support.

## Dependencies

The file depends on the external definition of `SCHED_FEAT`. It also depends on configuration symbols `CONFIG_HRTIMER_REARM_DEFERRED`, `CONFIG_PREEMPT_RT`, and `HAVE_RT_PUSH_IPI` to include or set selected features.

## Integration Points

The generated feature set is consumed by scheduler code through `sched_feat(NAME)` checks, such as RT runtime sharing in `rt.c`, RT push IPI selection in `rt.c`, and utilization estimation helpers in `pelt.h`. Debug and boot-time scheduler feature controls typically use this table as the canonical list of names and defaults.

## Risks

Defaults in this table change scheduler behavior globally, so small edits can alter latency, fairness, task placement, energy behavior, or RT response. Several flags are intentionally disabled by default because the implementation or annotations are incomplete or workload-sensitive. Conditional defaults also mean behavior can differ across PREEMPT_RT, hrtimer, and architecture builds.

## Test/Build Signals

Build signals are preprocessor-related: every feature must expand cleanly under all includers defining `SCHED_FEAT`, and conditional feature names must not be referenced when their config gate is absent. Runtime validation comes from scheduler debugfs feature toggling, scheduler selftests, latency tests, RT stress tests, and booting kernels with combinations of `CONFIG_PREEMPT_RT`, hrtick support, and `HAVE_RT_PUSH_IPI`.
