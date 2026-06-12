# Research: sources/linux/kernel/trace/trace_kprobe_selftest.c

## Purpose

This file provides a simple function used by kprobe tracing selftests. Keeping the function in its own compilation unit lets the build apply ftrace-related compiler flags so the selftest has a predictable probe target.

## Important APIs and Data Structures

- `kprobe_trace_selftest_target(int a1, int a2, int a3, int a4, int a5, int a6)` is the only defined API. It returns the sum of its six integer arguments.
- The declaration is supplied by `trace_kprobe_selftest.h`.

## Control Flow

There is no internal control flow beyond integer addition and return. The kprobe selftest code in `trace_kprobe.c` takes this function's address, creates an entry probe and a return probe for it, calls it with `1..6`, and expects the return value to be `21` while both probes record one hit.

## Dependencies

The file depends only on the local header `trace_kprobe_selftest.h`. Its functional dependency is external: kprobe tracing selftests require this symbol to be compiled as a probeable function.

## Integration Points

The integration point is the startup selftest path in `trace_kprobe.c`, which references `kprobe_trace_selftest_target` and uses it as the target for generated `p:testprobe` and `r:testprobe2` events.

## Risks

- Inlining, optimization, or build-flag changes that remove or hide the function would undermine the selftest target.
- Changing the arithmetic result would break the selftest's `ret == 21` check.

## Test and Build Signals

Build should emit a visible callable symbol for the target when kprobe selftests are configured. Runtime signal is the kprobe tracing startup selftest reporting success after both entry and return probes hit exactly once.
