# Research: sources/linux/lib/Kconfig.kfence

## Purpose
This file defines KFENCE configuration. KFENCE is a low-overhead, sampling-based heap memory safety detector intended to catch out-of-bounds, use-after-free, and invalid-free bugs with production-friendly overhead.

## Important APIs and data structures
The main symbols are `HAVE_ARCH_KFENCE` and menuconfig `KFENCE`. Tuning symbols include `KFENCE_SAMPLE_INTERVAL`, `KFENCE_NUM_OBJECTS`, `KFENCE_DEFERRABLE`, `KFENCE_STATIC_KEYS`, `KFENCE_STRESS_TEST_FAULTS`, and `KFENCE_KUNIT_TEST`.

## Control flow
Kconfig exposes KFENCE only for architectures that select `HAVE_ARCH_KFENCE`. Enabling it selects `STACKTRACE` and `IRQ_WORK`, then offers sampling interval, guarded-object pool size, timer behavior, static-key operation, stress fault injection, and KUnit tests.

## Dependencies
KFENCE depends on architecture support. Static-key mode additionally depends on `JUMP_LABEL`; KUnit tests depend on tracepoints and KUnit. The sample interval may also be overridden at boot using the documented boot parameter.

## Integration points
This file is sourced by `Kconfig.debug` under memory debugging. The selected symbols configure the KFENCE runtime outside this subset and affect allocator behavior. Its stacktrace and irq-work selections connect it to generic debugging and deferred-report infrastructure.

## Risks
KFENCE only samples allocations, so it detects a subset of memory bugs. Too few guarded objects or too long a sample interval can miss issues; too aggressive settings can increase overhead. `KFENCE_DEFERRABLE` can make sample timing unpredictable and is documented as incompatible with the KUnit test suite. Stress testing intentionally creates fault conditions.

## Test/build signals
Build signal is successful configuration with `CONFIG_KFENCE=y` on supported architectures. Runtime signals include guarded allocation reports and passing `KFENCE_KUNIT_TEST` when enabled without deferrable timer behavior.
