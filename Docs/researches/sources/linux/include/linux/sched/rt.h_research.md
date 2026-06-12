# Research: sources/linux/include/linux/sched/rt.h

## Purpose
Provides real-time scheduler priority classification, RT/deadline policy checks, RT mutex priority-inheritance hooks, and round-robin timeslice definition.

## Important APIs/Data Structures
Defines `rt_prio()`, `rt_or_dl_prio()`, `rt_task()`, `rt_or_dl_task()`, `rt_or_dl_task_policy()`, RT mutex hooks `rt_mutex_pre_schedule()`, `rt_mutex_schedule()`, `rt_mutex_post_schedule()`, `rt_mutex_get_top_task()`, `rt_mutex_setprio()`, `rt_mutex_adjust_pi()`, `normalize_rt_tasks()`, and `RR_TIMESLICE`.

## Control Flow
Priority helpers classify tasks by effective priority, including PI boosts. Policy helper classifies by scheduling policy and intentionally ignores PI boost. RT mutex support exposes top PI donor and priority adjustment hooks when configured; otherwise accessors return no effect.

## Dependencies
Includes `linux/sched.h`; depends on priority constants, task policy fields, RT mutex configuration, and HZ for RR timeslice.

## Integration Points
Used by scheduler classes, locking/PI code, sysrq normalization, and policy syscall paths.

## Risks
Confusing effective-priority checks with policy checks can treat PI-boosted tasks incorrectly. RT mutex helpers require holding `p->pi_lock` or task runqueue lock as documented.

## Test/Build Signals
Build with RT_MUTEXES on/off. Runtime signals include RT policy tests, RR timeslice behavior, priority inheritance lock tests, and `normalize_rt_tasks()` validation.
