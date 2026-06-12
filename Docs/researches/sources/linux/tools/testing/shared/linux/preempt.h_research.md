# Research: sources/linux/tools/testing/shared/linux/preempt.h

## Purpose
Stubs preemption control APIs for userspace shared tests.

## Important APIs/Data Structures
Defines `preempt_disable`, `preempt_enable`, and `in_interrupt()`.

## Control Flow
Kernel code can bracket critical regions with preemption macros, but userspace execution only updates or ignores the simplified state.

## Dependencies
May use the global `preempt_count` from `linux.c` through included declarations.

## Integration Points
Satisfies kernel code paths that require preemption APIs while testing data structures outside the kernel.

## Risks
Real scheduler/preemption effects are not modeled.

## Test/Build Signals
Compilation and tests that inspect simple preempt state validate the stub.
