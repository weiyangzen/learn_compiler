# Research: sources/linux/tools/testing/selftests/bpf/progs/trace_vprintk.c

## Purpose
This program tests `bpf_trace_vprintk` and the `bpf_printk` wrapper path with variadic argument arrays. It complements `trace_printk.c` by checking the vectorized printk helper.

## Important APIs and Data Structures
The important globals record return codes and run flags for vprintk/printk calls. The file uses stack argument arrays passed to `bpf_trace_vprintk` and also calls `bpf_printk`.

## Control Flow
The syscall fentry program prepares arguments, invokes `bpf_trace_vprintk`, invokes `bpf_printk`, and stores return values for the harness. It is single-pass and has no map state.

## Dependencies
It depends on BPF tracing headers, `bpf_misc.h` syscall naming support, and kernel support for `bpf_trace_vprintk`.

## Integration Points
Userspace triggers the syscall hook and reads globals. The integration point is the trace buffer helper API rather than packet or map behavior.

## Risks
The helper validates format strings and argument sizes, so compiler changes to stack layout or format constant placement can affect behavior.

## Test/Build Signals
Expected signals are successful load/attach and recorded helper return values showing the vprintk calls executed.
