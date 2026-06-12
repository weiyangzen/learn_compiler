# Research: sources/linux/arch/s390/lib/test_unwind.c

## Purpose
This file implements an extensive KUnit selftest for the s390 unwinder, exercising `unwind_for_each_frame()` across normal call chains, parked tasks, IRQ context, stack switching, kprobes, kretprobes, and ftrace.

## Important APIs/Data Structures
The central checker is `test_unwind()`, which records backtraces and verifies that `unwindme_func2` is followed by `unwindme_func1` without stray `arch_rethook_trampoline` frames. `struct unwindme` carries per-test state, while `struct test_params` plus `KUNIT_ARRAY_PARAM` generate a matrix of scenarios controlled by `UWM_*` flag bits.

## Control Flow
Each KUnit invocation selects one flag combination and routes into one of three execution modes: same-task unwinding, separate parked task unwinding, or timer/IRQ-driven unwinding. Helper paths then optionally insert kprobe, kretprobe, or ftrace instrumentation before calling into the unwind checker. The checker iterates frames, builds a textual backtrace, validates invariants, and reports detailed failures.

## Dependencies
The file depends on KUnit, the s390 unwinder, kthreads, timers, kallsyms, kprobes, ftrace, and IRQ helpers. Several scenarios are gated by config checks and use `kunit_skip()` when the required instrumentation support is absent.

## Integration Points
The local Makefile builds this under `CONFIG_S390_UNWIND_SELFTEST` with sibling-call optimization disabled. It validates interactions between the unwinder and several other kernel instrumentation subsystems.

## Risks
This test file is broad and concurrency-heavy. The main operational risks are flakiness around timing, instrumentation registration failures, or architecture changes that legitimately alter unwind shape and require test updates. The use of fake pt_regs and stack switching also means it exercises some brittle ABI assumptions by design.

## Test/Build Signals
This file is itself a strong test/build signal. A passing KUnit suite across the parameter matrix gives direct evidence that s390 unwind logic works across normal, interrupt, and instrumentation-mediated contexts.
