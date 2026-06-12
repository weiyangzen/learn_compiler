# Research: sources/linux/kernel/rcu/Kconfig.debug

## Purpose

`Kconfig.debug` defines RCU debugging, torture, scalability, tracing, and stall-diagnostics configuration options.

## Important APIs and Data Structures

- Lockdep/debug symbols: `PROVE_RCU`, `PROVE_RCU_LIST`.
- Test modules: `TORTURE_TEST`, `RCU_SCALE_TEST`, `RCU_TORTURE_TEST`, `RCU_REF_SCALE_TEST`.
- Torture detail controls: `RCU_TORTURE_TEST_CHK_RDR_STATE`, `RCU_TORTURE_TEST_LOG_CPU`, `RCU_TORTURE_TEST_LOG_GP`, and `TRIVIAL_PREEMPT_RCU`.
- Stall controls: `RCU_CPU_STALL_TIMEOUT`, `RCU_EXP_CPU_STALL_TIMEOUT`, `RCU_CPU_STALL_CPUTIME`, `RCU_CPU_STALL_NOTIFIER`.
- Instrumentation/debug controls: `RCU_TRACE`, `RCU_EQS_DEBUG`, `RCU_STRICT_GRACE_PERIOD`, `RCU_DYNTICKS_TORTURE`.

## Control Flow

This menu exposes debugging and test options mostly under `DEBUG_KERNEL`, `RCU_EXPERT`, or torture-test prerequisites. Tristate scale/torture/refscale entries select the shared `TORTURE_TEST` infrastructure. Stall timeout values are bounded with Kconfig ranges. Some options default from other debugging systems, such as `PROVE_RCU` following `PROVE_LOCKING` and `RCU_TRACE` defaulting on for `TREE_RCU`.

## Dependencies

The file depends on RCU core symbols from the main Kconfig, global debug symbols, `PROVE_LOCKING`, `DEBUG_KERNEL`, `PREEMPT_COUNT`, `PREEMPT_RCU`, `COMPILE_TEST`, and CPU-count limits for strict grace periods.

## Integration Points

Selections here compile test modules through the RCU Makefile and enable tracepoints or diagnostics consumed by RCU internals. Runtime module parameters in files such as `rcuscale.c` are only available when corresponding Kconfig symbols are enabled.

## Risks

Some options are explicitly not production-oriented. CPU-stall notifiers can suppress useful stall reports if callbacks hang. Strict grace periods and dynticks torture can severely degrade performance or increase OOM risk. Extra torture logging changes timing and can hide or expose races.

## Test and Build Signals

Build signals include `rcutorture.o`, `rcuscale.o`, and `refscale.o` selected by their tristates. Runtime signals include RCU stall warnings respecting configured timeouts, tracepoint availability under `RCU_TRACE`, lockdep RCU list reports when enabled, and loadable/built-in torture modules starting only when their options are set.
