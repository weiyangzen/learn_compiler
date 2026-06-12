# Research: sources/linux/arch/x86/include/asm/preempt.h

## Purpose
Implements the x86 preemption-count encoding, including the inverted need-reschedule bit and the static-call/thunk machinery used to invoke the preemption scheduler.

## Important APIs/Data Structures
- `__preempt_count` is the hot per-CPU state, and `PREEMPT_NEED_RESCHED` is intentionally stored inverted inside its high bit so a decrement to zero means 'can and should reschedule'.
- `preempt_count()`, `preempt_count_set()`, `set_preempt_need_resched()`, `clear_preempt_need_resched()`, and `test_preempt_need_resched()` define the architecture's public manipulation interface.
- `__preempt_count_add()`, `__preempt_count_sub()`, `__preempt_count_dec_and_test()`, and `should_resched()` are the hot-path arithmetic predicates that entry/exit code uses constantly.
- When `CONFIG_PREEMPTION` is enabled, `__preempt_schedule()` and `__preempt_schedule_notrace()` become inline asm calls to either static-call trampolines or fixed thunks depending on `CONFIG_PREEMPT_DYNAMIC`.

## Control Flow
This header encodes the fast-path control logic for preemption. Need-resched is folded into the counter so decrement-and-test can answer both 'am I at zero?' and 'is reschedule pending?' in one instruction. Dynamic preemption then chooses at build/runtime whether the actual schedule entry point is reached through static-call patching or a fixed thunk.

## Dependencies
- Includes: `<asm/rmwcc.h>`, `<asm/percpu.h>`, `<linux/static_call_types.h>`.
- Configuration gates visible in this header: `CONFIG_PREEMPTION`, `CONFIG_PREEMPT_DYNAMIC`.
- Externally supplied state or entry points referenced directly: `extern asmlinkage void preempt_schedule(void)`, `extern asmlinkage void preempt_schedule_thunk(void)`, `extern asmlinkage void preempt_schedule_notrace(void)`, `extern asmlinkage void preempt_schedule_notrace_thunk(void)`.
- Callable surface visible from this header includes `DECLARE_PER_CPU_CACHE_HOT`, `raw_cpu_and_4`, `raw_cpu_or_4`, `raw_cpu_add_4`, `raw_cpu_add_4`, `__percpu_arg`, `unlikely`, `preempt_schedule`, `preempt_schedule_thunk`, `preempt_schedule_notrace`, ....

## Integration Points
- Used directly by core scheduler, entry/exit, interrupt, and lock-debug code that manipulates preemption state.
- Built on top of x86 per-CPU accessors and static-call support.

## Risks
- The inverted-bit scheme is compact but easy to misunderstand; changing it carelessly will break every fast-path preemption predicate.
- Because these helpers live in hot entry paths, even small semantic or code-generation regressions have outsized performance and correctness impact.

## Test/Build Signals
- Coverage should include `CONFIG_PREEMPTION`, `CONFIG_PREEMPT_DYNAMIC`, and SMP workloads that heavily exercise entry/exit and scheduling.
- This header contains inline assembly or alternatives machinery, so objtool/assembler coverage matters in addition to C compilation.
