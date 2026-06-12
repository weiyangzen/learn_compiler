# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/timer_crash.c

## Purpose
This file is a regression smoke test for timer-related crash scenarios in array and hash map modes.

## Important APIs/data structures
The entry point is `test_timer_crash()`, which runs subtests through `test_timer_crash_mode()`. The mode enum has `MODE_ARRAY` and `MODE_HASH`. The file uses the generated `timer_crash.skel.h` skeleton and BSS fields `pid` and `crash_map`.

## Control flow
For each mode, the test opens and loads the skeleton, skips on `EOPNOTSUPP`, records the current PID in BSS, selects the target map type through `crash_map`, attaches the program, sleeps briefly, and destroys the skeleton. The absence of a kernel crash or attach/runtime assertion failure is the primary success condition.

## Dependencies
It depends on `test_progs.h`, generated `timer_crash.skel.h`, `getpid()`, and kernel support for BPF timers in the map configurations used by the BPF-side program.

## Integration points
`test_timer_crash()` exposes `array` and `hash` subtests to the selftest runner. The BPF program uses the PID and mode values written by userspace to restrict triggering and select the crash path.

## Risks
The test intentionally targets crash-prone behavior, so failures may appear as hangs or kernel faults rather than clean assertions. The one-microsecond sleep is only a small trigger window and relies on the BPF program's attach hook to exercise the relevant path quickly.

## Test/build signals
Build requires the generated timer crash skeleton. Runtime pass is attach plus clean destruction for both modes, or skip if timer support is unavailable.
