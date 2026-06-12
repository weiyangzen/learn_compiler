# Research: sources/linux/lib/Kconfig.kmsan

## Purpose
`Kconfig.kmsan` defines KernelMemorySanitizer configuration for detecting uses of uninitialized values through Clang compiler instrumentation.

## Important APIs/Data Structures
- `HAVE_ARCH_KMSAN` gates architecture support.
- `HAVE_KMSAN_COMPILER` probes for `-fsanitize=kernel-memory`.
- `KMSAN` enables the sanitizer, selecting `STACKDEPOT` and `STACKDEPOT_ALWAYS_INIT`.
- `KMSAN_CHECK_PARAM_RETVAL` controls eager checking of by-value function parameters and return values.
- `KMSAN_KUNIT_TEST` builds integration tests when KUnit and tracepoints are available.

## Control Flow
Kconfig enables `KMSAN` only when the architecture and compiler support it, `DEBUG_KERNEL` is enabled, KASAN and KCSAN are disabled, and `PREEMPT_RT` is not selected. Inside the `if KMSAN` block, parameter/return-value checking defaults on and KUnit tests default through `KUNIT_ALL_TESTS`.

## Dependencies
- Depends on `HAVE_ARCH_KMSAN`, `HAVE_KMSAN_COMPILER`, `DEBUG_KERNEL`, `!KASAN`, `!KCSAN`, and `!PREEMPT_RT`.
- Requires Clang according to the help text because the instrumentation is compiler-provided.
- KUnit tests depend on `TRACEPOINTS` and `KUNIT`.
- Sourced by `Kconfig.debug` under Memory Debugging.

## Integration Points
- Controls compiler instrumentation for tracking initializedness through kernel code.
- Integrates with stack depot to store report provenance.
- Provides test coverage through KMSAN KUnit scenarios that check report generation.

## Risks
- KMSAN is not intended for production and heavily increases memory footprint and slows the system.
- It is mutually exclusive with KASAN and KCSAN here; dependency changes must maintain workable sanitizer combinations.
- Disabling parameter/return checking changes the tracking model and can increase instrumentation code or produce corner-case reports around non-instrumented functions.
- `PREEMPT_RT` is excluded, so enabling it in real-time kernels would be unsupported.

## Test/Build Signals
- Build signal: Clang accepts `-fsanitize=kernel-memory` and a KMSAN config compiles without sanitizer-combination conflicts.
- Runtime signal: uninitialized-value test cases produce KMSAN reports with usable stack provenance.
- KUnit signal: `KMSAN_KUNIT_TEST` passes when enabled with `TRACEPOINTS` and `KUNIT`.

