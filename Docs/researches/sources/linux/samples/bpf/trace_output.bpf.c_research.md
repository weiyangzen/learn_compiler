# Research: sources/linux/samples/bpf/trace_output.bpf.c

## Purpose
- Small BPF program demonstrating `bpf_perf_event_output()` by emitting a timestamp on each `write()` syscall.

## Important APIs/Data Structures
- `my_map` is a `BPF_MAP_TYPE_PERF_EVENT_ARRAY` used as the perf output channel.
- `bpf_prog1()` in `SEC("ksyscall/write")` reads `bpf_ktime_get_ns()` and writes it to the perf event array.
- `BPF_F_CURRENT_CPU` routes each event to the current CPU's perf buffer.

## Control Flow
- Every hooked write syscall obtains a nanosecond timestamp and emits it as a fixed-size payload.
- The program returns 0 and does not alter syscall behavior.

## Dependencies
- Depends on syscall BPF attachment, perf event array maps, and `bpf_perf_event_output()` helper availability.
- Requires user space to create/read perf buffers for `my_map`.

## Integration Points
- Loaded by `trace_output_user.c`, which opens perf buffers and reports event rate.
- Map name `my_map` is the ABI between BPF and user program.

## Risks
- High write syscall rates can overflow perf buffers and lose samples.
- The payload is only a timestamp, so consumers must know the fixed data format.

## Test/Build Signals
- Build signal is successful BPF object compilation.
- Runtime signal is the user program receiving timestamp events and printing throughput.
