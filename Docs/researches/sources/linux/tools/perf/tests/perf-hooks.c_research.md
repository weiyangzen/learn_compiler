# Research: sources/linux/tools/perf/tests/perf-hooks.c

## Purpose
Tests perf hook registration, invocation, and crash recovery when a hook raises `SIGSEGV`.

## Important APIs/Data Structures
Local functions are `sigsegv_handler()`, `the_hook()`, and `test__perf_hooks()`. The perf hook APIs under test are `perf_hooks__set_hook()`, `perf_hooks__invoke_test()`, `perf_hooks__recover()`, and `perf_hooks__get_hook()`.

## Control Flow
The suite installs a SIGSEGV handler, registers `the_hook` under the `test` hook name, and invokes it. The hook mutates a flag then raises SIGSEGV. The signal handler calls `perf_hooks__recover()`, restores the default handler, and re-raises so recovery can unwind the faulty hook path.

## Dependencies
Depends on POSIX signals and perf's `perf-hooks.h` implementation. Debug logging comes from `debug.h`.

## Integration Points
Registered as the `perf hooks` C test suite. It validates that hook users can be isolated after a crash instead of leaving a bad callback installed.

## Risks
Signal behavior is delicate: alternate signal state, platform differences, or changes in hook recovery semantics can make this test noisy. It intentionally provokes a crash path.

## Test/Build Signals
The suite passes only when the hook flag becomes `1234` and `perf_hooks__get_hook("test")` returns no hook afterward. Otherwise it returns `TEST_FAIL`.
