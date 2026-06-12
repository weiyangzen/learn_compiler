# Research: sources/linux/arch/arm64/include/asm/preempt.h

## Purpose
This header defines arm64 preemption-count accessors and the architecture-specific interpretation of the packed `thread_info` preemption state.

## Important APIs/data structures
Important definitions include `PREEMPT_NEED_RESCHED`, `PREEMPT_ENABLED`, `preempt_count()`, `preempt_count_set()`, `set_preempt_need_resched()`, `clear_preempt_need_resched()`, `test_preempt_need_resched()`, `__preempt_count_add()`, `__preempt_count_sub()`, `__preempt_count_dec_and_test()`, and `should_resched()`. It also maps `__preempt_schedule()` and `__preempt_schedule_notrace()` either to dynamic-preemption entry points or to the normal schedule functions.

## Control flow
The logic operates on `current_thread_info()->preempt`, where count and resched state share a 64-bit field. The decrement-and-test path is the subtle one: it updates only the count portion, then checks either for a full zero result or reloads the combined field because an interrupt could have changed the reschedule bit between the non-atomic read and write. The bottom section switches between static and dynamic preemption entry points based on `CONFIG_PREEMPTION` and `CONFIG_PREEMPT_DYNAMIC`.

## Dependencies
It depends on `linux/thread_info.h` and the arm64 layout of `struct thread_info`, especially the packed `preempt_count` / `preempt.need_resched` union.

## Integration points
Scheduler entry code, irq return paths, and generic preemption macros use these helpers. The lazy MMU mode in `asm/pgtable.h` also relies on thread flags in adjacent thread-info state, so this header is part of the same low-level context-management substrate.

## Risks
Correctness depends on the exact bit layout of `thread_info`. Because the read/modify/write paths are intentionally lightweight rather than fully atomic, they assume the documented interrupt interaction and follow-up reload logic are sufficient. Any drift between the accessor logic and the `thread_info` layout would break rescheduling or preemption accounting.

## Test/build signals
Validation comes from scheduler, irq, and preemption-heavy runtime behavior across `CONFIG_PREEMPTION` and `CONFIG_PREEMPT_DYNAMIC` builds. There are no explicit asserts here; regressions typically appear as stalls, premature rescheduling, or corrupted preempt-count state.
