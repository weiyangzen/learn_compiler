# Research: sources/linux/include/linux/oom.h

## Purpose
Declares Out-Of-Memory killer data structures, constraints, scoring helpers, task marking, reaper hooks, and sysctl-facing knobs.

## Important APIs/data structures
Important types include `struct oom_control` and OOM constraint enums. APIs include badness scoring, victim selection/marking, `out_of_memory`, memcg OOM synchronization, OOM reaper queueing, sysrq-triggered OOM, and task/thread OOM state helpers.

## Control flow
Allocation failure paths populate an OOM control context, determine allowed memory/constraint scope, select or mark a victim, wake the OOM reaper, and coordinate memcg or system-wide recovery until memory is freed or allocation fails definitively.

## Dependencies
Depends on mm, memcg, nodemask, task/signal, sysctl, and scheduler interactions.

## Integration points
Integrates the page allocator, memory cgroups, cpuset/mempolicy constraints, task exit, and userspace-visible OOM behavior.

## Risks
Victim selection and task marking are high-impact: wrong constraints can kill unrelated tasks or fail to free memory. Races with exiting tasks and memcg OOM synchronization require careful state handling.

## Test/build signals
Build signals include mm and memcg code compiling under OOM configuration variants. Runtime signals include OOM reports, victim marking, reaper progress, and allocation recovery after kill.
