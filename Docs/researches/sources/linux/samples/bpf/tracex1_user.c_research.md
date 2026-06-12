# Research: sources/linux/samples/bpf/tracex1_user.c

## Purpose
- Minimal loader for the first tracing example, loading the BPF object and streaming kernel trace output to the terminal.

## Important APIs/Data Structures
- `bpf_object__open_file()`, `bpf_object__load()`, and `bpf_program__attach()` handle the libbpf lifecycle.
- `read_trace_pipe()` from sample helpers displays `bpf_trace_printk()` output.

## Control Flow
- `main()` derives the object name from `argv[0]`, loads and attaches all programs, then blocks reading trace pipe output.
- Cleanup is mostly process-exit based because the sample is intended to be interrupted by the user.

## Dependencies
- Depends on libbpf and sample helper headers.
- Requires the paired `tracex1.bpf.o` object and readable trace pipe.

## Integration Points
- User-space half of `tracex1.bpf.c`.
- Demonstrates libbpf auto-attach for tracing samples.

## Risks
- The program runs until interrupted, so automation needs timeout handling.
- Failure to mount tracefs or insufficient privileges prevents useful output.

## Test/Build Signals
- Successful start is silent or prints trace lines as events occur.
- Load or attach errors are printed and return a non-zero status.
