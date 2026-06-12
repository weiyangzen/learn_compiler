# Research: sources/linux/kernel/trace/trace_selftest_dynamic.c

## Purpose
`trace_selftest_dynamic.c` provides two simple noinline functions that dynamic ftrace selftests can filter, call, and count. The functions exist to produce stable mcount/fentry instrumentation targets.

## Important APIs/Data Structures
- `DYN_FTRACE_TEST_NAME()` and `DYN_FTRACE_TEST_NAME2()` are noinline, no-clone functions returning zero.
- The function names are macro-controlled by `trace.h`, allowing the selftest code to stringify and filter the exact symbol names.

## Control Flow
Each function immediately returns zero. Their only runtime purpose is to be called by the selftest suite so registered ftrace callbacks can observe predictable function-entry events.

## Dependencies
The file includes `linux/compiler.h` for `noinline` and `__noclone`, and `trace.h` for the dynamic ftrace test function name macros.

## Integration Points
`trace_selftest.c` calls these functions during dynamic ftrace, recursion, register, function graph, and direct-call tests. Ftrace filters use wildcarded stringified versions of their macro names to accommodate architecture-specific symbol prefixes.

## Risks
- If compiler attributes are removed or ignored, the functions could be optimized away or cloned, invalidating the selftests.
- The function names must remain in sync with `trace.h` macros and the filter strings in `trace_selftest.c`.

## Test/Build Signals
Successful dynamic ftrace selftests imply these functions were instrumented and called. Build failures usually indicate missing macro definitions or compiler attribute incompatibilities.
