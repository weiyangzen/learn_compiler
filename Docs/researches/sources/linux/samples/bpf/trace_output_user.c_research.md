# Research: sources/linux/samples/bpf/trace_output_user.c

## Purpose
- User-space perf-buffer consumer for the trace-output sample, measuring how many BPF-emitted events are received from write syscalls.

## Important APIs/Data Structures
- `time_get_ns()` provides monotonic timestamps for rate calculations.
- `print_bpf_output()` is the perf-buffer callback that counts events and periodically prints event rate.
- `perf_buffer__new()` and `perf_buffer__poll()` read samples from the BPF perf event array.
- `main()` loads the BPF object, attaches it, and polls until `MAX_CNT` events are seen.

## Control Flow
- The program opens/loads the paired BPF object, attaches its syscall program, creates a perf buffer on the output map, and enters a poll loop.
- Each callback updates global counters and prints elapsed event rate when thresholds are met.
- Cleanup frees the perf buffer, destroys links/object, and exits.

## Dependencies
- Depends on libbpf, the matching `trace_output.bpf.o`, and perf buffer support.
- Needs enough write syscall activity to generate events; the program's own output contributes to activity.

## Integration Points
- Consumes the `my_map` perf event array from `trace_output.bpf.c`.
- Demonstrates the classic BPF perf-output user/kernel integration pattern.

## Risks
- Perf-buffer drops can skew the measured event rate.
- A busy system or recursive output from printing can change the workload being measured.

## Test/Build Signals
- Passing signal is successful attachment plus event count progressing until `MAX_CNT`.
- Failure appears as libbpf open/load/attach or perf-buffer creation errors.
