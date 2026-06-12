# Research: sources/linux/samples/bpf/trace_event_user.c

## Purpose
- User-space loader and exerciser for the perf-event stack sampling BPF program, attaching it to task-specific and all-CPU perf events and printing collected stacks.

## Important APIs/Data Structures
- `print_ksym()`, `print_addr()`, and `print_stack()` translate stack addresses using sample tracing helpers.
- `print_stacks()` iterates the BPF `counts` map and resolves frames from the `stackmap` map.
- `generate_load()` performs reads/writes to create observable sampled activity.
- `test_perf_event_all_cpu()` and `test_perf_event_task()` attach the BPF program to perf events in different scopes.
- `test_bpf_perf_event()` configures multiple perf event attributes and runs the checks.

## Control Flow
- `main()` loads the BPF object, records map fds, initializes kallsyms, and calls the perf-event test suite.
- The test opens perf events, attaches the BPF program, enables events, generates load, disables events, and then prints collected stack maps.
- Map contents are inspected to confirm expected read/write activity was observed.

## Dependencies
- Depends on libbpf, `perf-sys.h`, `trace_helpers.h`, kallsyms loading, and perf_event_open permissions.
- Requires the matching `trace_event_kern.o` object and kernel support for BPF perf_event programs.

## Integration Points
- Pairs with `trace_event_kern.c` through the `counts` and `stackmap` maps.
- Integrates with perf software/hardware event sampling and stack symbolization helpers.

## Risks
- Perf permissions, `perf_event_paranoid`, missing symbols, or unavailable callchains can make tests fail independent of BPF logic.
- All-CPU attachments require per-CPU event handling and can behave differently in containers or restricted environments.

## Test/Build Signals
- Passing signal is successful perf attachment, generated load, and stack output without error exits.
- The program prints stack summaries and exits non-zero through `err_exit()` on setup or validation failure.
