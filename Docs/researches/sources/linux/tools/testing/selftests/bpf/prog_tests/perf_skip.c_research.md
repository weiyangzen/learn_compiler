# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/perf_skip.c

## Purpose
This serialized selftest checks that a perf-event BPF program can suppress a hardware-breakpoint sample and that a suppressed sample does not consume the perf event's refresh budget.

## Important APIs/data structures
- Global `sigio_count` and `sigtrap_count` track asynchronous perf notifications.
- `handle_sigio()` and `handle_sigtrap()` validate `SIGIO`/`SIGTRAP` delivery; `handle_sigtrap()` expects `TRAP_PERF`.
- `test_function()` is the instruction breakpoint target.
- `serial_test_perf_skip()` configures `PERF_TYPE_BREAKPOINT` with `HW_BREAKPOINT_X`, `sigtrap`, and `PERF_EVENT_IOC_REFRESH`.

## Control flow
The test installs signal handlers, loads `test_perf_skip`, opens a hardware execution breakpoint on `test_function`, enables async owner delivery, and refreshes the event for one allowed sample. After attaching the BPF handler, it first sets `skel->bss->ip` to the function address so the BPF program suppresses the sample and verifies no signals. It then clears the IP so one sample is delivered and verifies both signal counts are one. A third function call should not signal because the perf refresh budget has been consumed.

## Dependencies
Requires hardware breakpoint perf support, `SIGTRAP` perf delivery, `fcntl(F_SETOWN_EX)`, `PERF_EVENT_IOC_REFRESH`, and generated `test_perf_skip` skeleton. Unsupported breakpoint support is skipped for `ENOENT` or `EOPNOTSUPP`.

## Integration points
The BPF program's `.bss->ip` field controls whether the sample should be skipped. The test uses libbpf perf-event attachment and the selftest serialized runner due to process-global signal handlers.

## Risks
Signal-handler global state and process-wide signal disposition require careful cleanup. Hardware breakpoint semantics vary across architectures and virtualized environments. Future changes must preserve handler restoration on every exit path.

## Test/build signals
Pass requires no signal for the suppressed sample, one `SIGIO` and one `SIGTRAP` for the allowed sample, and no additional signals after the single refresh allowance is used.
