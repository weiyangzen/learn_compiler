# Research: sources/linux/lib/tests/test_fprobe.c

## Purpose
This file is a KUnit sanity suite for the fprobe infrastructure, validating entry handlers, exit handlers, symbol selection, private entry data, handler-based skipping, and multiple fprobes on the same target.

## Important APIs/Data Structures
The tests use `struct fprobe`, `register_fprobe()`, `register_fprobe_syms()`, `unregister_fprobe()`, `ftrace_regs_get_return_value()`, `ftrace_location_range()`, and `kallsyms_lookup_size_offset()`. The noinline targets `fprobe_selftest_target()` and `fprobe_selftest_target2()` are called indirectly through function pointers to avoid inlining.

## Control Flow
`fprobe_test_init()` seeds `rand1`, assigns target function pointers, and records ftrace IPs. Entry handlers verify non-preemptible context, target IPs, and optional per-entry data. Exit handlers validate return values and the entry-derived state. Individual KUnit cases register probes by wildcard pattern or explicit symbols, call targets, assert counters/values, and unregister. The skip case sets a nonzero entry return value so the exit handler is not called. The multi-probe test registers two probes in both orders and verifies all handlers fire once.

## Dependencies
The suite depends on KUnit, fprobe/ftrace, kallsyms, random number helpers, and architectures/configurations where the target functions have usable ftrace locations.

## Integration Points
It registers suite `fprobe_test` with an `.init` callback. It directly exercises the public fprobe registration API and ftrace return-value accessors.

## Risks
The tests are sensitive to inlining, missing ftrace instrumentation, incorrect ftrace IP resolution, and handler context rules. Global state such as `current_test`, counters, and `entry_return_value` must be reset between cases.

## Test/Build Signals
Successful KUnit execution indicates fprobe registration/unregistration, wildcard and symbol matching, entry data propagation, skip semantics, and coexisting fprobes work for the compiled target.
