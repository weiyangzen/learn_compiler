# Research: sources/linux/tools/perf/tests/fdarray.c

## Purpose
This file tests the `fdarray` helper used by perf polling code. It validates filtering entries by `revents` masks and adding descriptors with automatic array growth.

## Important APIs/data structures
The key structure is `struct fdarray`, whose `entries` hold `fd`, `events`, and `revents`. The tested APIs are `fdarray__new()`, `fdarray__filter()`, `fdarray__add()`, `fdarray__delete()`, and `fdarray__fprintf()`. Local helpers initialize predictable `revents` state and conditionally print debug output.

## Control flow
`test__fdarray__filter()` creates a five-entry array, then checks four cases: no entries filtered, all entries filtered, only one entry left, and two entries left. `test__fdarray__add()` starts with capacity two, adds descriptors until the third and fourth additions force growth, and checks descriptor ordering plus requested event masks after every add.

## Dependencies
The file depends on `api/fd/array.h`, `poll.h`, perf debug verbosity, and the test harness macros. No kernel perf event access is required.

## Integration points
`fdarray` underpins poll loops around perf mmap buffers, control pipes, and workload descriptors. Correct filtering is important when removing hung-up or errored file descriptors without corrupting remaining event sources.

## Risks
The tests are structural and do not exercise real `poll()` calls. They assume the filter compacts entries in a stable way and that growth preserves previous entries. Macro error messages include a minor index typo in one debug print, but the actual checks are correct.

## Test/build signals
Registered as two suites: `fdarray__filter` and `fdarray__add`. Failures report unexpected filtered counts, missing allocation after growth, or mismatched stored fd/event values.
