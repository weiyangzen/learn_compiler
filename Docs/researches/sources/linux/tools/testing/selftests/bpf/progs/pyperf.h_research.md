# Research: sources/linux/tools/testing/selftests/bpf/progs/pyperf.h

## Purpose

`pyperf.h` implements the shared Python stack sampling logic for pyperf selftests, including PID configuration, Python object offset handling, symbol interning, stack IDs, and event emission.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `raw_tracepoint/kfree_skb`.
- Maps/data stores: `BPF_MAP_TYPE_HASH`, `BPF_MAP_TYPE_ARRAY`, `BPF_MAP_TYPE_PERF_EVENT_ARRAY`, `BPF_MAP_TYPE_STACK_TRACE`.
- Callable/program entry points: `get_frame_data`, `process_frame_callback`, `__on_event`, `on_event`.
- Local types: `process_frame_ctx`.

## Control Flow

The raw tracepoint handler looks up PID-specific interpreter offsets, resolves the current Python thread state from TLS or configured state, walks Python frame links up to the selected bound, interns symbols in `symbolmap`, records kernel/user stack IDs, updates success statistics, and submits an `Event` through the perf event map. Build macros switch between unrolled loops, `bpf_loop`, iterators, global functions, and subprogram calls without changing the userspace contract.

## Dependencies

- Includes: `linux/sched.h`, `linux/ptrace.h`, `stdint.h`, `stddef.h`, `stdbool.h`, `linux/bpf.h`, `bpf/bpf_helpers.h`, `bpf_misc.h`, `bpf_compiler.h`.
- BPF helpers/kfunc-style calls: `bpf_probe_read_user`, `bpf_probe_read_user_str`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_get_current_pid_tgid`, `bpf_get_current_comm`, `bpf_get_stackid`, `bpf_get_current_task`, `bpf_get_smp_processor_id`, `bpf_loop`, `bpf_for`, `bpf_perf_event_output`.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`raw_tracepoint/kfree_skb`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- CO-RE offsets and probe reads are sensitive to kernel or userspace structure layout changes and must stay bounded.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
