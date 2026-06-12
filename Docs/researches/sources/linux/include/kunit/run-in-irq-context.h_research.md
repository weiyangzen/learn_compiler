# Research: sources/linux/include/kunit/run-in-irq-context.h

## Purpose
This header provides a KUnit helper for repeatedly invoking a test callback from task, hardirq, and softirq contexts. It is aimed at validating code paths that behave differently when interrupt state or FPU/vector usability changes.

## Important APIs/Data Structures
`struct kunit_irq_test_state` tracks the callback, caller-specific state, per-context failure flags, atomic call counters, timer interval, an `hrtimer`, and BH work. The exported inline helper is `kunit_run_irq_test()`.

## Control Flow
`kunit_run_irq_test()` initializes an on-stack hard hrtimer and BH work item, starts the timer, then loops in task context until enough iterations and at least one call from each context have happened or one second expires. The timer callback runs in hardirq context, adapts the interval on slow systems, queues BH work, and records failures. The work function runs in softirq context. The helper cancels/flushes both async mechanisms and reports KUnit expectations.

## Dependencies
It depends on KUnit assertions, `hrtimer`, `workqueue`, atomic operations, timekeeping, jiffies, and context predicates such as `in_hardirq()`.

## Integration Points
Crypto, architecture, or low-level tests can wrap context-sensitive callbacks with this helper.

## Risks
Callbacks must tolerate concurrent execution in three contexts. Sleepable operations, non-atomic shared state, excessive runtime, or unsafe stack lifetime assumptions can corrupt results.

## Test/Build Signals
Successful runs show nonzero hardirq and softirq counters and no failure flags. Build requires timer/workqueue APIs and a KUnit test configuration.
