# Research: sources/linux/samples/bpf/trace_event_kern.c

## Purpose
- Perf-event BPF program that records kernel and user stack traces for sampled events and counts occurrences keyed by pid, command, and stack ids.

## Important APIs/Data Structures
- `struct key_t` contains pid, command, kernel stack id, and user stack id.
- `counts` is a hash map from `key_t` to occurrence count.
- `stackmap` is a `BPF_MAP_TYPE_STACK_TRACE` map storing stack frames.
- `bpf_prog1()` in `SEC("perf_event")` calls `bpf_get_stackid()` for kernel and user stacks and updates `counts`.

## Control Flow
- For each perf event, the program captures current pid/comm, stack ids, and increments the matching count entry.
- Negative stack ids are still stored as part of the key so user space can report failed stack capture cases.
- Map update is lookup-then-increment or create-with-one.

## Dependencies
- Depends on perf-event BPF context, stack trace maps, and helpers `bpf_get_current_pid_tgid()`, `bpf_get_current_comm()`, and `bpf_get_stackid()`.
- Requires user-space loader support to attach the program to software/hardware perf events.

## Integration Points
- Loaded by `trace_event_user.c`, which attaches it to perf events and prints stack summaries.
- The map names `counts` and `stackmap` are consumed directly by the user program.

## Risks
- Stack capture can fail depending on perf settings, frame pointers, callchain availability, or user stack access permissions.
- Hash-map cardinality can grow quickly under broad sampling.

## Test/Build Signals
- Runtime signal is non-empty `counts` and stack entries printed by the user program after generating load.
- Build signal is verifier acceptance of the perf_event section and stack-map use.
