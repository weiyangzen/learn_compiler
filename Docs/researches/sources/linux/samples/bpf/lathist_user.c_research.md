# Research: sources/linux/samples/bpf/lathist_user.c

## Purpose
Loads the preemption latency histogram BPF program and renders per-CPU log2 latency distributions.

## Important APIs/Data Structures
Defines `struct cpu_hist`, global `cpu_hist[MAX_CPU]`, helpers `stars`, `print_hist`, and `get_data`.

## Control Flow
`main` opens `<argv0>_kern.o`, loads it, finds `my_lat`, attaches every program, then every five seconds reads all CPU/bucket entries and clears/redraws the histogram.

## Dependencies
Depends on libbpf, paired `lathist_kern.o`, kprobe support, and terminal escape handling for screen clearing.

## Integration Points
Pairs directly with `lathist_kern.c` and is built as the `lathist` BPF sample.

## Risks
`links[2]` assumes exactly two programs. The histogram ignores CPUs above four because constants must match the BPF side. Cleanup is unreachable during the infinite loop unless an attach/load error occurs.

## Test/Build Signals
Runtime output should show CPU sections with bucket counts and star bars. Build must link libbpf successfully.
