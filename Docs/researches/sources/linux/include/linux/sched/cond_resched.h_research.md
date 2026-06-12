# Research: sources/linux/include/linux/sched/cond_resched.h

## Purpose
Compatibility forwarding header for conditional rescheduling APIs now exposed through `linux/sched.h`.

## Important APIs/Data Structures
No local APIs are declared. The include imports `cond_resched()`, `_cond_resched()`, `cond_resched_lock()`, and read/write rwlock variants from `linux/sched.h`.

## Control Flow
Only preprocessor inclusion occurs; any runtime behavior comes from the included scheduler header.

## Dependencies
Depends entirely on `linux/sched.h` and its configuration-dependent preemption/RCU support.

## Integration Points
Allows legacy include sites to request conditional rescheduling interfaces without naming the full scheduler header directly.

## Risks
The shim offers no isolation from the large scheduler include graph. Misunderstanding it as a narrow header can hide include dependencies in users.

## Test/Build Signals
Build-only signal: include users compile and resolve conditional rescheduling macros under preempt and non-preempt configurations.
